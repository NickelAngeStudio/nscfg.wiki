[1. Arm documentation behavior](#1-arm-documentation-behavior)<br>
[2. Dependency tags](#2-dependency-tags)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Enabling dependency tags](#enabling-dependency-tags)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Preview tags](#preview-tags)

## 1. Arm documentation behavior
By default, **ALL** arms let `cargo doc` document their content when `doc` is not defined in arm.<br>

**That mean that items with the same name in declaration will create a panic! conflict during documentation.**
```
// This will conflict 
target_cfg!{
   linux => {
       /// Linux same name
       pub fn same_name() {}
   },
   windows => {
       /// Windows same name
       pub fn same_name() {}
   }
}
```

_**Thankfully, there exists 3 solution for that problem.**_

### Solution 1
See if the same name item can be implemented instead.
```
impl MyStruct {
   // This will NOT conflict when in implementation, even with same name.
   target_cfg!{
       linux => {
           /// Linux same name
           pub fn same_name() {}
       },
       windows => {
           /// Windows same name
           pub fn same_name() {}
       }
    }
}
```

### Solution 2
Have only one arm documented. Deactivate `doc` on other arms using `!doc & ()`.
```
// This will NOT conflict 
target_cfg!{
   linux => {
       /// Linux same name
       pub fn same_name() {}
   },
   !doc & windows => { // deactivate documentation for this arm.
       /// Windows same name
       pub fn same_name() {}
   }
}
```



### Solution 3
Disable this auto doc feature by inserting
```
nscfg_autodoc = { value = "false" }
```
in your `.cargo/config.toml` `[env]` section.

You will then have to specify which arm to document with `doc | ()`.
```
// This will NOT conflict 
target_cfg!{
   doc | linux => {  // Activate doc for this arm.
       /// Linux same name
       pub fn same_name() {}
   },
   windows => {
       /// Windows same name
       pub fn same_name() {}
   }
}
```

_**Make sure to revisit your generated documentation after disabling auto doc feature.**_

## 2. Dependency tags
As seen in [features](Features#5-automatic-docsrs-dependency-tag), nscfg can generate those tags.

### Enabling dependency tags
To get those tags on [docs.rs](https://docs.rs/), you first need to copy-paste those at the end of your `Cargo.toml`:
```
[package.metadata.docs.rs]
all-features = true
rustdoc-args = ["--cfg", "docsrs"]
```

then add this to your `src/lib.rs` and/or `src/main.rs`
```
#![cfg_attr(docsrs, feature(doc_cfg))]
```

### Preview tags
<ins>**Wait! I did those steps and them tags don't appear when I run `cargo doc`!**</ins>

_**Bad news**... those can be previewed only on nightly toolchain (which [docs.rs](https://docs.rs/) uses) ..._

_**Good news everyone!**_, you only need to install the nightly toolchain!
```
rustup install nightly
```

then run 
```
RUSTDOCFLAGS="--cfg docsrs" cargo +nightly doc --all-features
```

to view tags locally.