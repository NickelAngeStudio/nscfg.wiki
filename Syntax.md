[1. Simplified syntax](#1-simplified)<br>
[2. Legacy syntax](#2-legacy)<br>
[3. Macros](#3-macros)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[target_cfg!](#target_cfg)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[match_cfg!](#match_cfg)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[meta_cfg](#meta_cfg)<br>
[4. Predicates](#4-predicates)<br>
[5. Aliases](#5-aliases)<br>
[6. Modifiers](#6-modifiers)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Activate (+)](#activate-)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Deactivate (-)](#deactivate--)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Panic (@)](#panic-)<br>
[7. Customization](#7-customization)

## 1. Simplified
Simplified syntax uses aliases and predicates separated by `&` and `|` instead of `all()` and `any()`. Negation is done via `!` instead of `not()`. You can also group them with parenthesis `()`.

That means that 
```
#[cfg(all(not(windows), any(target_architecture="x86", feature="myfeature")))]
```
becomes
```
!windows & (x86:ar | myfeature:ft)
```
**Notes:** 
* `x86:ar` is a predicate shortcut. `ar` means `target_architecture` while `x86` is the value targeted. You can get a list of predefined shortcut [here](#4-predicates).
* `windows` is an alias. Aliases don't have predicate shortcuts. You can get a list of predefined aliases [here](#5-aliases).
* Negation `!` can also be used before parenthesis `()`. Ex. : `windows | !(x86:ar | myfeature:ft)` is valid.

## 2. Legacy
You can also use legacy syntax instead of simplified syntax. The `#[cfg()]` part is mandatory.

**Notes:** 
* Legacy and simplified syntax can't be mixed on the same arm.

## 3. Macros
### target_cfg!
This macro is used exclusively in the item declaration part of your code. It will `panic!` if used inside a function. Contrary to `match_cfg!`, any matching arm WILL be included and not all cases are covered with a `wildcard(_)`.

```
target_cfg! {
    `simplified or legacy` => {
        ... [0..N] items ...
     },
    `simplified or legacy` => {},
}
```
**Notes:** 
* The right hand side `{}` braces can be ignored for just 1 item.

* target_cfg! always wrap arm with `doc | (arm)` if `doc` is not defined in the arm (even for legacy syntax). This allow `cargo doc` to always generate documentation for each arm. This feature can be deactivated. [More details here](Documentation)

### match_cfg!
This macro is used exclusively inside functions. The first matching arm is evaluated and all possible values must be covered with a [wildcard](https://doc.rust-lang.org/reference/patterns.html#wildcard-pattern).

```
fn foo() {
    match_cfg! {
        `simplified or legacy` => {
            ... [0..N] ...
         },
        `simplified or legacy` => {},
        _ => {}   // Mandatory wildcard arm.
    }
}

// This also works
fn foo() {
    let os = match_cfg! {
        linux => "linux",
        #[cfg(windows)] => "windows",
        _ => "unknown"
    };

    println!("Your operating system is {}", os);
}
```

### meta_cfg
meta_cfg is an attribute proc macro and work exactly like [cfg](https://doc.rust-lang.org/rust-by-example/attribute/cfg.html) but with support of simplified syntax or legacy syntax.

```
#[meta_cfg(`simplified or legacy`)]

// Legacy
#[meta_cfg(#[cfg(all(not(windows), target_architecture="x86", feature="myfeature")])]

// Simplified
#[meta_cfg(!windows & x86:ar & myfeature:ft)]
```

**Notes:** 
* Like `target_cfg!`, `meta_cfg` always wrap arm with `doc | (arm)` if `doc` is not defined in the arm (even for legacy syntax). This allow `cargo doc` to always generate documentation targeted item. This feature can be deactivated. [More details here](Documentation)

## 4. Predicates
Below is the list of predefined aliases with their respective value.
| Predicate | Target                  | Description | Examples |
|-----------|------------------------|-------------|----------|
| **ar**    | _[target_arch](https://doc.rust-lang.org/reference/conditional-compilation.html#target_arch)_          | Option set once with the target's CPU architecture.| x86_64:ar<br>arm:ar |
| **tf**    | _[target_feature](https://doc.rust-lang.org/reference/conditional-compilation.html#target_feature)_       | Option set for each platform feature available for the current compilation target. | sse4.1:tf<br>avx2:tf |
| **os**    | _[target_os](https://doc.rust-lang.org/reference/conditional-compilation.html#target_os)_            | Option set once with the target's operating system. | ios:os<br>android:os |
| **fm**    | _[target_family](https://doc.rust-lang.org/reference/conditional-compilation.html#target_family)_        | Option providing a more generic description of a target. | unix:fm<br>wasm:fm |
| **ev**    | _[target_env](https://doc.rust-lang.org/reference/conditional-compilation.html#target_env)_           | Option set with further disambiguating information about the target platform. | gnu:ev<br>msvc:ev |
| **ed**    | _[target_endian](https://doc.rust-lang.org/reference/conditional-compilation.html#target_endian)_        | Option set once with either a value of "little" or "big" depending on the endianness of the target's CPU. | little:ed<br>big:ed
| **pw**    | _[target_pointer_width](https://doc.rust-lang.org/reference/conditional-compilation.html#target_pointer_width)_ | Option set once with the target's pointer width in bits. | 32:pw<br>64:pw |
| **vn**    | _[target_vendor](https://doc.rust-lang.org/reference/conditional-compilation.html#target_vendor)_        | Option set once with the vendor of the target. | apple:vn<br>fortanix:vn |
| **at**    | _[target_has_atomic](https://doc.rust-lang.org/reference/conditional-compilation.html#target_has_atomic)_    | Option set for each bit width that the target supports atomic loads, stores, and compare-and-swap operations. | 64:at<br>ptr:at |
| **ft**    | _[feature](https://doc.rust-lang.org/cargo/reference/features.html)_              | Mechanism to express [conditional compilation](https://doc.rust-lang.org/reference/conditional-compilation.html) and [optional dependencies](https://doc.rust-lang.org/cargo/reference/features.html#optional-dependencies). | webp:ft<br>std:ft |
| **pn**    | _[panic](https://doc.rust-lang.org/reference/conditional-compilation.html#panic)_                | Option set depending on the panic strategy. | abort:pn<br>unwind:pn |
| **_**         | _n/a_  | Wildcard is used to write value as is.<br>Ex. : `windows:_` become `#[cfg(windows)]`  | windows:_ <br>unix:_ |

You can also define your own predicates. [See here](Customization#3-predicate)

## 5. Aliases
Below is the list of predefined aliases with their respective value.
| Alias   | Value                             |
|---------|-----------------------------------|
| **linux**   | _linux:os_                          |
| **unix**    | _unix:__                            |
| **windows** | _windows:__                         |
| **macos**   | _macos:os_                          |
| **android** | _android:os_                        |
| **ios**     | _ios:os_                            |
| **wasm**    | _wasm:__                            |
| **doc**     | _doc:__                             |
| **test**    | _test:__                            |
| **debug**    | _debug_assertions:__                |
| **desktop** | _linux:os \| windows:_ \| macos:os_ |
| **mobile**  | _android:os \| ios:os_              |

You can also define your own aliases. [See here](Customization#2-alias)

## 6. Modifiers
nscfg provides 3 arm modifier that must be written as the first character of an arm. They are used for debug testing and will panic! on release compilation. 

This behaviour can be changed by inserting 
```
nscfg_release_modifier_behaviour = { value = "ignore", force = true }
```
in the `[env]` section of your `config.toml`. By doing so, modifiers will be ignored at compile time instead of panic!.

### Activate (+)
Inserting `+` before an arm will activate it.
```
// First arm will be activated even if the operating system `foo` doesn't exists.
target_cfg!{
    + foo:os => ...,
    foo:os => ...,
}
```

**Note :**  match_cfg! macro can only have 1 `+` modifier.

### Deactivate (-)
Inserting `-` before an arm will deactivate it, even if condition happen to be true.
```
// #[cfg(all())] is always true but won't activate because of `-`
target_cfg!{
    - #[cfg(all())] => ...,
    desktop => ...,
}
```
**Note :**  match_cfg! wildcard arm `_` cannot have `-` modifier.

### Panic (@)
Inserting `@` before one or many arms will cause the macro to panic! with the details of those arms. This allow you to see what nscfg write in the TokenStream. Of course they need to be removed to resume execution.

```
target_cfg! {
    @ desktop => mod desktop_only;,
    @ mobile => mod mobile_only;,
}
```
will panic! with the message 
```
proc macro panicked
message: 
*** Macro panicked because some arm have the `@` modifier ***

Arm : desktop
Syntax : Simplified
Modifier : Panic
Predicates : any(target_os = "linux", any(windows, target_os = "macos"))
#[cfg()] : #[cfg(any(doc, any(target_os = "linux", any(windows, target_os = "macos"))))]
#[cfg_attr()] : #[cfg_attr(docsrs, doc(cfg(any(target_os = "linux", any(windows, target_os = "macos")))))]
Content : mod desktop_only

Arm : mobile
Syntax : Simplified
Modifier : Panic
Predicates : any(target_os = "android", target_os = "ios")
#[cfg()] : #[cfg(any(doc, any(target_os = "android", target_os = "ios")))]
#[cfg_attr()] : #[cfg_attr(docsrs, doc(cfg(any(target_os = "android", target_os = "ios"))))]
Content : mod mobile_only
```

## 7. Customization
Ready to customize? [See here](Customization)