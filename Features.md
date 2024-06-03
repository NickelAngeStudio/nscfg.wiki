[1. Simplified syntax](#1-simplified-syntax)<br>
[2. Arm-like matching system](#2-arm-like-matching-system)<br>
[3. Multiple items per arm](#3-multiple-items-per-arm)<br>
[4. Performance](#4-performance)<br>
[5. Automatic docs.rs dependency tag](#5-automatic-docsrs-dependency-tag)<br>
[6. Aliases](#6-aliases)<br>
[7. Customizable](#7-customizable)<br>
[8. Syntax verification](#8-syntax-verification)<br>
[9. Stable toolchain compatibility](#9-stable-toolchain-compatibility)<br>
[10. And more!](#10-and-more)

## 1. Simplified syntax
nscfg uses a simplified predicate syntax with `! (not)`, `& (and)`, `| (or)` and parenthesis.

>This
>```
>all(not(features = "vulkan"), any(target_os = "windows", target_os = "android"))
>```
>becomes
>```
>!vulkan:ft & (windows:os | android:os)
>```

## 2. Arm-like matching system.
nscfg proc macro uses pattern syntax similar to Rust [match](https://doc.rust-lang.org/rust-by-example/flow_control/match.html).

```
// target_cfg! is used for declaration
target_cfg!{
    linux:os => pub mod linux_mod,
    windows:os => pub mod windows_mod,
    macos:os | ios:os => {
        pub mod macos;
    }
}

// match_cfg! is used inside a function and require a Wildcard `_` arm.
pub fn foo() -> usize {
    let a = match_cfg!{
        linux:os => 5,
        windows:os => 10,
        _ => panic!("Platform not supported!"),
    };
    a
}
```

## 3. Multiple items per arm

No need to repeat yourself, you can pack an arm as much as you want.
```
target_cfg!{
    windows:os => {
        /// Fn foo doc
        pub fn foo() {}

        #[doc(hidden)]
        mod footo { }

        pub struct foorer {}
        pub enum foorest {}

        [... imagine 1000 others items here...]
    },

}
```

## 4. Performance
:heavy_check_mark: No runtime cost, everything is handled during compilation.

:hourglass: Minimal compilation overhead.
>[![nscfg-performance](https://github.com/NickelAngeStudio/nscfg/actions/workflows/nscfg-performance.yml/badge.svg)](https://github.com/NickelAngeStudio/nscfg/actions/workflows/nscfg-performance.yml)

## 5. Automatic docs.rs dependency tag
Want those dependency tag without the extra meta code? [Click here to see how](Documentation)
![Tag](https://github.com/NickelAngeStudio/nscfg/blob/main/img/tag.png?raw=true)


## 6. Aliases
nscfg contains 12 aliases to simplify long conditional configuration. [See the list here](Syntax#5-aliases)

>This
>```
>any(target_os = "windows", target_os = "linux", target_os = "macos")
>```
>has an alias like this
>```
>desktop
>```

## 7. Customizable
Create your own aliases! [See here!](Customization#2-alias)

>This
>```
>all(unix, target_pointer_width = "32")
>```
>could be an your own alias like this
>```
>unix32
>```

## 8. Syntax verification
Syntax is verified and error are reported.

## 9. Stable toolchain compatibility
nscfg only uses stable features thus can be compile via the Rust stable toolchain.

## 10. And more! 
* Integration tested! [![nscfg-integration](https://github.com/NickelAngeStudio/nscfg/actions/workflows/nscfg-integration.yml/badge.svg)](https://github.com/NickelAngeStudio/nscfg/actions/workflows/nscfg-integration.yml) 
* Stress tested! [![nscfg-stress](https://github.com/NickelAngeStudio/nscfg/actions/workflows/nscfg-stress.yml/badge.svg)](https://github.com/NickelAngeStudio/nscfg/actions/workflows/nscfg-stress.yml)
* [Legacy syntax support.](Syntax#2-legacy)
* [Customize your own predicates](Customization#3-predicate).
* [Documentation friendly](Documentation).
* [Quickly activate/deactivate configuration for tests](Syntax#6-modifiers)
* Are you still reading this? [Get started and discover them all!](https://github.com/NickelAngeStudio/nscfg/wiki/Getting-started)



