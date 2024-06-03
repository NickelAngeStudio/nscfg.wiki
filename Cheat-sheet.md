**Item declaration `target_cfg!` syntax**
```
target_cfg!{
    !? alias* (| &)? !? value:pred* => {},+
    #[cfg(legacy_syntax)] => {},+
}
```
**Inside function `match_cfg!` syntax**
```
fn fn_name() {
    match_cfg!{
        !? alias* (| &)? !? value:pred* => {},+
        #[cfg(legacy_syntax)] => {},+
        _ => {}+?     // Mandatory wildcard arm
    };?
}
```
**Item declaration attribute `meta_cfg` syntax**
```
#[meta_cfg(!? alias* (| &)? !? value:pred*)]
item
 
#[meta_cfg(#[cfg(legacy_syntax)])]
item
```

| Predicate | Target                  | | Alias | value |
|-----------|------------------------|-|-------------|----------|
| **ar**    | _[target_arch](https://doc.rust-lang.org/reference/conditional-compilation.html#target_arch)_         | | **linux**   | _linux:os_                          |
| **tf**    | _[target_feature](https://doc.rust-lang.org/reference/conditional-compilation.html#target_feature)_    | |  **unix**    | _unix:__                            |
| **os**    | _[target_os](https://doc.rust-lang.org/reference/conditional-compilation.html#target_os)_           | | **windows** | _windows:__                         |
| **fm**    | _[target_family](https://doc.rust-lang.org/reference/conditional-compilation.html#target_family)_     |   | **macos**   | _macos:os_                          |
| **ev**    | _[target_env](https://doc.rust-lang.org/reference/conditional-compilation.html#target_env)_          | | **android** | _android:os_                        |
| **ed**    | _[target_endian](https://doc.rust-lang.org/reference/conditional-compilation.html#target_endian)_     |   | **ios**     | _ios:os_                            |
| **pw**    | _[target_pointer_width](https://doc.rust-lang.org/reference/conditional-compilation.html#target_pointer_width)_ | | **wasm**    | _wasm:__                            |
| **vn**    | _[target_vendor](https://doc.rust-lang.org/reference/conditional-compilation.html#target_vendor)_      |  | **doc**     | _doc:__                             |
| **at**    | _[target_has_atomic](https://doc.rust-lang.org/reference/conditional-compilation.html#target_has_atomic)_   | | **test**    | _test:__                            |
| **ft**    | _[feature](https://doc.rust-lang.org/cargo/reference/features.html)_            |  | **debug**    | _debug_assertions:__                |
| **pn**    | _[panic](https://doc.rust-lang.org/reference/conditional-compilation.html#panic)_              |  | **desktop** | _linux:os \| windows:_ \| macos:os_ |
| **_**         |   | | **mobile** | _android:os \| ios:os_              |

| Modifiers | Description |
|-|-|
| **+**| Activate an arm |
| **-** | Deactivate an arm |
| **@** | Make arm panic! with arm details |

### `.cargo/config.toml`
```
[env]
# Custom alias
nscfg-{alias_name} = { value = "{alias_value}", force = false }

# Custom predicate
nscfg_predicate-{shortcut} = { value = "{predicate_name} = \"{}\"", force = true }

# Disable auto doc
nscfg_autodoc = { value = "false" }

# Ignore modifiers at release
nscfg_release_modifier_behaviour = { value = "ignore" }
```
