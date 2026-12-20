# Rattle in Git Call (alpha)

> **Alpha.** Rattle is an experimental language. Its authors state that it is
> not security audited and not for production use. Use Rattle in Corezoid for
> experiments, not for production processes. The API on this page can change.
> Send feedback and questions to Corezoid support
> ([support@corezoid.com](mailto:support@corezoid.com)).

[Rattle](https://github.com/anthropics/rattle) is a Rust-like language with
contracts and proofs, published by Anthropic as a research preview. The
**Git Call** node of Corezoid can build and run Rattle code.

## Contents

- [Quick start](#quick-start)
- [The handler](#the-handler)
- [The `gitcall::Value` type](#the-gitcallvalue-type)
- [Errors](#errors)
- [Example: order total](#example-order-total)
- [Limits](#limits)
- [Security](#security)
- [Your own installation](#your-own-installation)
- [Links](#links)

## Quick start

1. Add a **Git Call** node to a process.
2. Select the language **Rattle (Alpha)**.
3. Paste this code into the code editor:

   ```rust
   #![dialect(Rust)]

   use gitcall::Value;

   pub fn handle(mut data: Value) -> Result<Value, String> {
       data.set("lang", Value::from("rattle"));
       Ok(data)
   }
   ```

4. Click **Build** (**Rebuild** if the node was built before). Wait for `Done` in the build log.
5. Deploy the process and send a task, for example `{"a": 1}`.

The task leaves the node with `{"a": 1, "lang": "rattle"}`.

The build log has this line:
`note: this build checks no proof, so no theorem covers it`. This is correct.
See [Limits](#limits).

You can also keep the code in a Git repository. Set the repository and the
path in the node. The file name must be `usercode.rt`. Ready examples:
[corezoid/gitcall-examples, folder `rattle`](https://github.com/corezoid/gitcall-examples/tree/master/rattle).

## The handler

The code must have this function:

```rust
pub fn handle(data: Value) -> Result<Value, String>
```

- `data` is the task data, a JSON object.
- `Ok(value)` sets the new task data. `value` must be an object.
- `Err(message)` fails the task with `message`.
- `#![dialect(Rust)]` in the first line selects the Rust dialect of Rattle.
  Arithmetic overflow and a bad index then stop the task with an error.

## The `gitcall::Value` type

`Value` is a JSON value: `Null`, `Bool(bool)`, `Number(String)`,
`String(String)`, `Array(Vec<Value>)`, `Object(Vec<(String, Value)>)`.

| Call | Result |
|---|---|
| `data.get("key")` | `Option<&Value>`: a member of an object |
| `data.set("key", value)` | Sets a member |
| `data.remove("key")` | `Option<Value>`: removes a member |
| `value.as_str()` | `Option<&str>` |
| `value.as_i64()` | `Option<i64>`: integers only. `1.0` gives `None` |
| `value.as_bool()` | `Option<bool>` |
| `value.as_array()` | `Option<&Vec<Value>>` |
| `value.is_null()` | `bool` |
| `Value::from(x)` | From `bool`, `i64`, `&str`, `String`, `Vec<Value>` |
| `Value::number("1.5")` | `Option<Value>`: a number from its JSON text |
| `Value::object()` | An empty object |

A number keeps its original text. Data that your code does not change goes
back unchanged, for example `1.50` stays `1.50`.

## Errors

Return `Err` to fail the task with your own message:

```rust
#![dialect(Rust)]

use gitcall::Value;

pub fn handle(_data: Value) -> Result<Value, String> {
    Err(String::from("my custom user error"))
}
```

The task goes to the error output of the node. Corezoid adds the error to the
task data. Your message is at the end of the description:

```json
{
  "__conveyor_git_call_return_type_tag__": "git_call_executing_error",
  "__conveyor_git_call_return_type_error__": "software",
  "__conveyor_git_call_return_description__": "usercode: response has error: code: 1, message: rattle execution error: my custom user error"
}
```

## Example: order total

Input: `{"items": [{"price": 1250, "qty": 2}, {"price": 300, "qty": 1}]}`.
Output: the same data, plus `"total": 2800` and `"items_count": 2`.

```rust
#![dialect(Rust)]

use gitcall::Value;

pub fn handle(mut data: Value) -> Result<Value, String> {
    let Some(items) = data.get("items").and_then(Value::as_array) else {
        return Err(String::from("items must be an array"));
    };

    let mut total: i64 = 0;
    let mut count: i64 = 0;
    for item in items {
        let Some(price) = item.get("price").and_then(Value::as_i64) else {
            return Err(String::from("price must be an integer"));
        };
        let Some(qty) = item.get("qty").and_then(Value::as_i64) else {
            return Err(String::from("qty must be an integer"));
        };
        if price < 0 || qty < 0 {
            return Err(String::from("price and qty must not be negative"));
        }
        // Checked arithmetic: a huge order is an error, not a wrong total.
        let Some(line) = price.checked_mul(qty) else {
            return Err(String::from("the order is too large"));
        };
        let Some(sum) = total.checked_add(line) else {
            return Err(String::from("the order is too large"));
        };
        total = sum;
        count += 1;
    }

    data.set("total", Value::from(total));
    data.set("items_count", Value::from(count));
    Ok(data)
}
```

## Limits

- Only the Rattle standard library is available. There is no package manager
  and no HTTP client.
- A build command (build script) is not supported.
- One task runs for 30 seconds at most.
- Task data: 16 MiB at most. JSON nesting: 128 levels at most.
- Architecture: amd64 only.
- **Git Call builds the code without proofs.** You can write `requires` and
  `ensures` contracts, but Git Call does not check them. The result is not a
  verified program.

## Security

Corezoid treats the Rattle compiler and the compiled code as untrusted. The
guarantees of the language are not part of the security boundary. The
boundary is the container of the node, the same as for every other language
of Git Call:

- The code runs as a user without privileges, with no Linux capabilities.
- The file system of the container is read-only. `/tmp` is available for
  temporary files.
- The runtime image has no shell and no other programs.
- Each task runs in a new process with a time limit.
- The code has no access to the Kubernetes API of the cluster.
- In the Corezoid cloud, the code cannot connect to private network addresses.

## Your own installation

Rattle needs GitCall 2.12.2 or later: Helm chart
[`0.3.24`](https://github.com/corezoid/gitcall/releases/tag/0.3.24). The
**Rattle (Alpha)** item in the Git Call node needs the Corezoid web interface
7.0.2 or later.

- Builds and services of Rattle need amd64 nodes: a Docker daemon on amd64
  and amd64 nodes for the usercode pods.
- GitCall pulls the build image
  `hub.corezoid.com/public/rattle-toolchain`. If the cluster pulls images
  from a mirror, copy the image to the mirror and set its full reference in
  `global.gitcall.rattle_build_image`.
- An earlier GitCall answers `language rattle is not supported`.

## Links

- Examples: <https://github.com/corezoid/gitcall-examples/tree/master/rattle>
- Rattle: <https://github.com/anthropics/rattle>
- Language guide: <https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md>
- Rust dialect: <https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md>
- Threat model of Rattle: <https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md>
