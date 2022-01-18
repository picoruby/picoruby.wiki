
## Summary

I have been implementing three mrbgems in order to integrate PicoRuby compiler and mruby VM.

## Submit date

January 18th, 2022

## Implementation as of today

- https://github.com/hasumikin/mruby-pico-compiler
- https://github.com/hasumikin/mruby-bin-picorbc
- https://github.com/hasumikin/mruby-bin-microruby

To use these, create `build_config/microruby.rb` in mruby which checked out 3.0.0:

```ruby
MRuby::Build.new do |conf|
  conf.toolchain :gcc
  conf.gem git: 'https://github.com/hasumikin/mruby-pico-compiler.git', branch: 'master'
  conf.gem git: 'https://github.com/hasumikin/mruby-bin-picorbc.git', branch: 'master'
  conf.gem git: 'https://github.com/hasumikin/mruby-bin-microruby.git', branch: 'master'
  conf.gem core: 'mruby-print' # Optional
  conf.cc.defines << "NDEBUG"
  conf.cc.defines << "MRBC_ALLOC_LIBC"
  conf.cc.defines << "REGEX_USE_ALLOC_LIBC"
end
```

Then `rake MRUBY_CONFIG=microruby` makes these binaries:

- `build/host/bin/picorbc`: PicoRuby compiler that doesn't depend on mruby
- `build/host/bin/microruby`: MicroRuby command that is an integration of PicoRuby compiler and mruby VM

As of now, `microruby` command is only able to be executed with `-e` option.
PicoRuby compiler is going to have to implement functionality related to mrbc_context in order to handle other options like `-r`.

### Memory consumption

This section shows a comparison of executing `(mruby|microruby) -e 'puts "hello world"'`

#### mruby

build_config/minimal.rb:

```
MRuby::Build.new do |conf|
  conf.toolchain :gcc
  conf.gem core: "mruby-bin-mruby"
  conf.gem core: 'mruby-print'
end
```

```
--------------------------------------------------------------------------------
Command:            _mruby-minimal/build/host/bin/mruby -e puts "hello world"
Massif arguments:   --stacks=yes
ms_print arguments: massif.out.28421
--------------------------------------------------------------------------------


    KB
136.1^                                                                     #
     |                                                                     #
     |                                                                     #
     |                                                                     #
     |                                                                     #
     |                                                                     #
     |                                                                     #
     |                                                                     #
     |                                                         :@::::@::::@#:
     |                                                    @:@@@:@::::@::::@#:
     |                                   ::@::::@:::@:@:::@:@@@:@::::@::::@#::
     |                    @ ::::::::::::@::@ :::@: :@:@:::@:@@@:@::::@::::@#::
     |            @@@:::::@:::::::::::::@::@ :::@: :@:@:::@:@@@:@::::@::::@#::
     |            @  :::::@ ::::::::::::@::@ :::@: :@:@:::@:@@@:@::::@::::@#::
     |            @  :::::@ ::::::::::::@::@ :::@: :@:@:::@:@@@:@::::@::::@#::
     |            @  :::::@ ::::::::::::@::@ :::@: :@:@:::@:@@@:@::::@::::@#::
     |            @  :::::@ ::::::::::::@::@ :::@: :@:@:::@:@@@:@::::@::::@#::
     |            @  :::::@ ::::::::::::@::@ :::@: :@:@:::@:@@@:@::::@::::@#::
     |            @  :::::@ ::::::::::::@::@ :::@: :@:@:::@:@@@:@::::@::::@#::
     |            @  :::::@ ::::::::::::@::@ :::@: :@:@:::@:@@@:@::::@::::@#::
   0 +----------------------------------------------------------------------->Mi
     0                                                                   1.169

Number of snapshots: 99
 Detailed snapshots: [1, 3, 13, 19, 34, 37, 43, 46, 50, 56, 58, 61, 63, 66, 69, 78, 88, 89, 90, 91, 92, 93, 94 (peak)]
```

#### microruby

build_config/microruby.rb:

```
(shown before)
```

```
--------------------------------------------------------------------------------
Command:            _mruby-microruby/build/host/bin/microruby -e puts "hello world"
Massif arguments:   --stacks=yes
ms_print arguments: massif.out.20292
--------------------------------------------------------------------------------


    KB
88.09^                                                                     :
     |                                                                ::@@#::
     |                                                      ::::::::::::@ #::
     |                                                    :@: ::: : : ::@ #:::
     |                                      ::::::::::@::::@: ::: : : ::@ #:::
     |                               @@:::::: : :::: :@:: :@: ::: : : ::@ #:::
     |                       ::::::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @@@::::@@::::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
     |            @  ::: @ : ::: ::::@ ::: :: : :::: :@:: :@: ::: : : ::@ #:::
   0 +----------------------------------------------------------------------->Mi
     0                                                                   1.173

Number of snapshots: 54
 Detailed snapshots: [1, 9, 13, 22, 34, 38, 47, 48 (peak)]
```

## To-Do list until the final report

(I'm not sure if all the items can be done. The list is sorted by priority)

- Implementing functionality related to mrbc_context in PicoRuby compiler
- Making an mrbgem: "mruby-bin-microirb"
- Finding a good way to integrate mruby-pico-compiler and mruby/c to make `picoruby`
  - It will be making an mrbgem named like "mruby-bin-picoruby"
- Improving PicoRuby compiler so that `mruby/mrblib/*rb` can be compiled
- Amending the build process of mruby to compile mrblib by picorbc instead of mrbc
  - Adding a rake option to the mruby build system not to make mrbc
  - PicoRuby will come to be built by the mruby build system without making mruby
  - PRK Firmware will include the mrbgem "mruby-picoruby" as a submodule
