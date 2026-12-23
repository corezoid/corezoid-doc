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
- [Proofs](#proofs)
- [Several files: code and proofs](#several-files-code-and-proofs)
- [When a goal is not proved](#when-a-goal-is-not-proved)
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

The build log ends with `proofs: CHECKED`. See [Proofs](#proofs).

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

## Proofs

Git Call checks the proofs of the whole program when it builds the node. If a
statement has no proof, the build fails and the build log shows the statement.
The last line of a successful build log is `proofs: CHECKED`.

What you get with no extra work: Rattle proves that code in the Rust dialect is
memory safe. The code may still return an error, stop or give a wrong answer.

To prove more, write a contract. This function promises that a discount is
never above 50 percent:

```rust
#![dialect(Rust)]

use gitcall::Value;

/// Keeps a discount between 0 and 50 percent, whatever the task says.
pub fn safe_discount(percent: u64) -> u64
    ensures { result ≤ 50 }
{
    if percent > 50 { 50 } else { percent }
}

pub fn handle(mut data: Value) -> Result<Value, String> {
    let Some(asked) = data.get("discount").and_then(Value::as_i64) else {
        return Err(String::from("discount must be an integer"));
    };
    let percent = if asked < 0 { 0 } else { asked as u64 };
    data.set("discount", Value::from(safe_discount(percent) as i64));
    Ok(data)
}
```

`{"discount": 80}` gives `{"discount": 50}`. Now make a mistake: write
`percent > 60` in place of `percent > 50`. The build fails, and the log names
an input that breaks the promise: `args.percent` = `51`.

- `requires { ... }` is what the caller must ensure. `ensures { ... }` is what
  the function promises. The text in the braces is mathematics, not Rattle code.
- Rattle tries to prove each contract automatically. If it can't, simplify the
  contract, or add a proof file: see
  [Several files: code and proofs](#several-files-code-and-proofs).
- A proof can't use axioms.
- To build without proofs, add this line to `usercode.rt`:
  `// gitcall: unproved`. The log then says `proofs: OFF`. Nothing checks the
  contracts, and even safe code can corrupt its own memory.

A checked proof covers what the contract says, and nothing more. Rattle is
experimental and has known bugs, so do not use the result as a security guarantee.

## Several files: code and proofs

A loop often needs an invariant: a fact that stays true on each turn. It goes in
a separate file, in the proof language AnTT. You can write such files in the node.

1. Open the code editor of the node. The tab `usercode.rt` is your code.
2. Select **+** beside the tabs. Select a template, or write a file name.
3. Edit the file in its tab. The node keeps all the files together.
4. Build the node. The build log names each statement that has no proof.

| File | What it is for |
|---|---|
| `specs/Lib.antt` | Definitions for contracts. In a contract, write `specs.name` |
| `proofs/Invariants.antt` | Loop invariants |
| `proofs/Lib.antt` | Proofs that Rattle can't find itself |
| `lemmas/...` | Lemmas for your proofs |

- The example
  [`proved_count`](https://github.com/corezoid/gitcall-examples/tree/master/rattle/proved_count)
  has three files. It proves that a loop counts exactly. Change `x > limit` to
  `x >= limit`, and the build fails.
- With your own `proofs/Lib.antt`, keep this line. Without it, Rattle does not
  prove the other statements automatically:
  `pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic`.
- A Git repository works as before: put the same folders beside `usercode.rt`.
  If you set a repository and also write a file in the node, the file of the node
  replaces the file of the same name. An empty `usercode.rt` tab means the file
  from the repository.
- The limits are 32 files besides `usercode.rt`, and 1 MiB for all of them.
- In the API and in an exported process, the files are in the field `code`. A line
  `// gitcall:file specs/Lib.antt` starts each file.

See also the [language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md).

## When a goal is not proved

If a build fails, the node shows a card below the build log for each goal that
Rattle can't prove. The card names the function and the line, and gives one main action:

| What Rattle found | Main action |
|---|---|
| Values that break the contract, for example `percent = 51` | **Go to line**. Correct the code or the contract |
| A loop without an invariant | **Add an invariant**. Write what stays true on each turn |
| A definition that Rattle can't see inside | **Add abbrev** |
| `proofs/Lib.antt` without the automatic tactic | **Turn on the automatic tactic** |
| No values that break it, and no proof | **Add a proof** |

The button writes a template to the correct file and opens it beside your code.
A template is only a start: write your invariant or your proof in it, then build again.

For example, Rattle can't prove this contract itself:

```rust
pub fn cube(x: u8, y: u8) -> bool
    requires { x ≤ y }
    ensures { x * x * x ≤ y * y * y }
{
    true
}
```

Select **Add a proof**. In `proofs/Lib.antt`, add the lemma below the other `from`
lines, and name it in place of `grind_qf`:

```
from native.Nat use mul-le-mul

pub cube-returns {𝓁} : cube-returns-goal {𝓁}
cube-returns known = grind mul-le-mul
```

The next build ends with `proofs: CHECKED`.

## Limits

- Only the Rattle standard library is available. There is no package manager
  and no HTTP client.
- A build command (build script) is not supported.
- One task runs for 30 seconds at most.
- Task data: 16 MiB at most. JSON nesting: 128 levels at most.
- Architecture: amd64 only.
- One build has 2 GiB of memory and 5 minutes. A usual build takes 1 to 2 minutes, because it checks the proofs.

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

Rattle with proof checking needs GitCall 2.12.3 or later: Helm chart
[`0.3.25`](https://github.com/corezoid/gitcall/releases/tag/0.3.25). GitCall
2.12.2 builds the same code but does not check the proofs. The
**Rattle (Alpha)** item in the Git Call node needs the Corezoid web interface
7.0.2 or later.

- Builds and services of Rattle need amd64 nodes: a Docker daemon on amd64
  and amd64 nodes for the usercode pods.
- GitCall pulls the build image
  `hub.corezoid.com/public/rattle-toolchain`. If the cluster pulls images
  from a mirror, copy the image to the mirror and set its full reference in
  `global.gitcall.rattle_build_image`. The image takes 3.3 GB on the disk of the
  amd64 Docker daemon.
- Several files in the node need GitCall 2.12.4 or later. An earlier version has
  no tabs for them and refuses such code in the build.
- The cards for goals that are not proved need the Corezoid web interface 7.0.2.3
  or later.
- An earlier GitCall answers `language rattle is not supported`.

## Links

- Examples: <https://github.com/corezoid/gitcall-examples/tree/master/rattle>
- Rattle: <https://github.com/anthropics/rattle>
- Language guide: <https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md>
- Rust dialect: <https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md>
- Threat model of Rattle: <https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md>
