## target_cfg!

### Multiple item in one arm
target_cfg! can contain multiple items in one arm.
```
target_cfg!{
    linux => {
        mod linux_only;

        pub fn for_linux_only(){
          ...
        }

        struct MyLinuxStruct {
           ...
        }
    },
}
```

### Adding to existing code
Since target_cfg! activate any matching arm, you can use it to add some feature to existing code.
```
target_cfg!{
     linux => {
        struct MyLinuxStruct {

        }
     },
     linux & sse4.1:tf => {
        impl MyLinuxStruct {
          ... code that use sse4.1 ...
        }
     },
     linux & !sse4.1:tf => {
        impl MyLinuxStruct {
          ... code that doesn't use sse4.1 ...
        }
     },
}
```

### Implementation
target_cfg! can be use in item implementation.
```
struct MyStruct{
   ...
}

impl MyStruct {
    target_cfg!{
        linux => {
           /// Linux version of MyStruct::new()
           pub fn new() -> MyStruct {
             ....
           }

        },
        windows => {
           /// Windows version of MyStruct::new()
           pub fn new() -> MyStruct {
             ....
           }
        },
    }
}

```



## match_cfg!

### Function body
match_cfg! can be used for different function body according to configuration.
```
fn transform() {
    match_cfg! {
	linux => {
           // Transform code for linux here
           ...
        },
	windows => {
           // Transform code for windows here
           ...
        },
	_ => todo()!, // Will panic! with not implemented
    }
}
```
### Variable value
match_cfg! can be used for different variable value according to configuration.
```
let os_name = match_cfg! {
	linux => "linux",
	windows => "windows",
	_ => "unknown",
}; // Must not forget `;`
```

### Parameter value
match_cfg! can be used for different parameter value according to configuration.
```
let os_name = String::from(match_cfg! {
	linux => "linux",
	windows => "windows",
	_ => "unknown",
});
```

### Return value
match_cfg! can be used to return a different value according to configuration.
```
fn os_name() -> String {
    match_cfg! {
        linux => String::from("linux"),
        windows => String::from("windows"),
        _ => String::from("unknown"),
    }
}
```

### Contant definition
match_cfg! can be used in the item declaration zone for constant.
```
const os_name : &str = match_cfg! {
	linux => "linux",
	windows => "windows",
	_ => "unknown",
};
```

### Debug and not debug
match_cfg! wildcard arm is always not() the others.
```
// Get if is debug on runtime
fn is_debug() -> bool{
     match_cfg!{
        debug => true,
        _ => false,
     }
}
```

## meta_cfg

### Wrap existing #[cfg()]
You can wrap your previous #[cfg()] to generate doc and dependency tags.<br>
**Before**
```
#[cfg(windows)]
mod winmod;
```
**After**
```
#[meta_cfg(#[cfg(windows)])]
mod winmod;
```