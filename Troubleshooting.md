### If your problem isn't answered here, feel free to [create a discussion about it here](https://github.com/NickelAngeStudio/nscfg/discussions/categories/q-a).

[1. Rust-analyzer panic when using custom aliases and/or types.](#ra_panic_cs)<br>
[2. Inactive code isn't grayed out.](#inactive_code)<br>
[3. Error `proc macro cfg_target not expanded: no proc macro dylib present`.](#dylib)<br>
[4. Dependency tags don't appear when I run `cargo doc`](#dep_tag)<br>

#### <a name="ra_panic_cs">1. Rust-analyzer panic when using custom aliases and/or types.</a>

* Make sure the custom aliases and/or types are correctly written in `config.toml`.
* Sometime [rust-analyzer](https://rust-analyzer.github.io/) doesn't load `config.toml` `[env]` variables before parsing macros. The fastest way to fix it is to use rust-analyzer `Reload Workspace` function.

***

#### <a name="inactive_code">2. Inactive code isn't grayed out.</a>

* No solution right now, this seems to be a `rust-analyzer` issue that doesn't reprocess proc macro tokenstream.
```
// Even this doesn't dim inactive code
#[proc_macro]
pub fn test_cfg(item: TokenStream) -> TokenStream { item }

test_cfg!{
    #[cfg(target_os="foo")]
    pub fn foo(){

    }
}
```
***

#### <a name="dylib">3. Error `proc macro cfg_target not expanded: no proc macro dylib present`</a>

* Usually happens when adding custom aliases and/or types and rust-analyzer failed to reload the [env] variables. The fastest way to fix it is to use rust-analyzer `Reload Workspace` function.

***

#### <a name="dep_tag">4. Dependency tags don't appear when I run `cargo doc`</a>

* [See `Preview tags` section in documentation](Documentation#preview-tags)


