[1. Installation](#one-installation)<br>
[2. Documentation dependency tags (optional)](#two-documentation-dependency-tags-optional)<br>
[3. All done](#three-all-done)<br>

## <a name="install">1. Installation</a>
Execute this command in your Rust project folder.
```
cargo add nscfg
```

## <a name="setup">2. Documentation dependency tags (optional)</a>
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

## 3. All done.
[Learn how to use the syntax.](Syntax)