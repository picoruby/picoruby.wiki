## Summary

- [PicoRuby](#PicoRuby): built by rake task
- [Syntax](#Syntax): improved to compile mrblib
- [Presym](#Presym): picorbc accepts `-S` option to dump C struct
- [MicroRuby](#MicroRuby): an integration of PicoRuby compiler and mruby VM

## Author

Monstarlab https://monstar-lab.com

HASUMI Hitoshi https://hasumikin.com/about

## Submit date

March 21th, 2022

## PicoRuby

PicoRuby, an integration of PicoRuby compiler and mruby/c VM, used to be built by make.
Now it's built by mruby's build system which is written in Ruby (rake).

PicoRuby's build process looks like this:

- Build `libmruby_core.a` which consists of objects of PicoRuby compiler
- Build `picorbc` binary which doesn't depend on mruby
- Compile mruby/c's mrblib Ruby files by pirorbc
- Build `libmruby.a` which consists of objects of PicoRuby compiler and mruby/c VM
- Build two binaries: `picoruby` and `picoirb`

Both `libmruby_core.a` and `libmruby.a` don't include objects of mruby.

Because PicoRuby takes advantage of mruby's build system as it is, you can build PicoRuby by putting the code below named `picoruby.rb` in build_config of mruby where 3.0.0 tag is checked out then hitting `MRUBY_CONFIG=picoruby rake`.

```ruby
MRuby::Build.new do |conf|
  conf.toolchain

  disable_presym
  conf.mrbcfile = "#{conf.build_dir}/bin/picorbc"

  ENV['MRUBYC_BRANCH'] = "mrubyc3"
  ENV['MRUBYC_REVISION'] = "2e93033"
  conf.gem github: 'hasumikin/mruby-mrubyc', branch: 'master'
  conf.gem github: 'hasumikin/mruby-pico-compiler', branch: 'master'
  conf.gem github: 'hasumikin/mruby-bin-picorbc', branch: 'master'
  conf.gem github: 'hasumikin/mruby-bin-picoruby', branch: 'master'
  conf.gem github: 'hasumikin/mruby-bin-picoirb', branch: 'master'

  conf.cc.defines << "DISABLE_MRUBY"
  if ENV["PICORUBY_DEBUG_BUILD"]
    conf.cc.defines << "PICORUBY_DEBUG"
    conf.cc.flags.flatten!
    conf.cc.flags.reject! { |f| %w(-g -O3).include? f }
    conf.cc.flags << "-g3"
    conf.cc.flags << "-O0"
  else
    conf.cc.defines << "NDEBUG"
  end
  conf.cc.defines << "MRBC_ALLOC_LIBC"
  conf.cc.defines << "REGEX_USE_ALLOC_LIBC"
  conf.cc.defines << "MRBC_USE_HAL_POSIX"
end
```

## Syntax

The capability of PicoRuby compiler has been improved in terms of Ruby syntax.
As a result, picorbc can compile all the Ruby files in mruby/mrblib/ directory.

## Presym

Presym (preallocated symbols) is introduced in mruby 3.0 to reduce RAM consumption by allocating symbols at the compile moment.

Since the best point of PicoRuby is small footprint, picorbc should cover presym-build.
In order to do that, picorbc accepts `-S` option and produces C struct dump without any mrbc's help.

## MicroRuby

Synthesizing all the effort above, now you can build MicroRuby that is an integration of PicoRuby compiler and mruby VM.

`mruby/build_config/microruby.rb` should look like this:

```ruby
MRuby::Build.new do |conf|
  conf.toolchain

  conf.mrbcfile = "#{conf.build_dir}/bin/picorbc"

  conf.gem git: 'https://github.com/hasumikin/mruby-bin-picorbc.git', branch: 'master'
  conf.gem git: 'https://github.com/hasumikin/mruby-pico-compiler.git', branch: 'master'
  conf.gem git: 'https://github.com/hasumikin/mruby-bin-microruby.git', branch: 'master'
  conf.gem core: 'mruby-print'

  conf.cc.defines << "MRBC_ALLOC_LIBC"
  conf.cc.defines << "REGEX_USE_ALLOC_LIBC"
end
```

In the top directory of mruby where 3.0.0 tag is checked out, `MRUBY_CONFIG=microruby rake` command brings `microruby` binary to you.

During this build process, none of mrbc related source is compiled because picorbc is already able to compile mruby/mrblib/*.rb and also dump their C struct.

### RAM consumption

Let me show you some *massif* as usual.

The config for the `mruby` binary created for comparison looks like this:

```ruby
MRuby::Build.new do |conf|
  conf.toolchain
  conf.gem core: "mruby-bin-mruby"
  conf.gem core: 'mruby-print'
end
```

The result of `valgrind --tool=massif --stacks=yes bin/mruby -e puts "hello world"`:

```
    KB
136.1^                                                                      #
     |                                                                      #
     |                                                                      #
     |                                                                      #
     |                                                                      #
     |                                                                     @#
     |                                                                     @#
     |                                                                     @#
     |                                                          @::::@:::::@#:
     |                                                    @@@@:@@::::@:::::@#:
     |                                   ::@:::::@:::::@::@@@@:@@::::@:::::@#:
     |                      :@:::@:::::::@:@:::::@:::::@::@@@@:@@::::@:::::@#:
     |            @@@::::::::@:::@:::::: @:@:::::@:::::@::@@@@:@@::::@:::::@#:
     |            @  ::::::::@:::@:::::: @:@:::::@:::::@::@@@@:@@::::@:::::@#:
     |            @  ::::::::@:::@:::::: @:@:::::@:::::@::@@@@:@@::::@:::::@#:
     |            @  ::::::::@:::@:::::: @:@:::::@:::::@::@@@@:@@::::@:::::@#:
     |            @  ::::::::@:::@:::::: @:@:::::@:::::@::@@@@:@@::::@:::::@#:
     |            @  ::::::::@:::@:::::: @:@:::::@:::::@::@@@@:@@::::@:::::@#:
     |            @  ::::::::@:::@:::::: @:@:::::@:::::@::@@@@:@@::::@:::::@#:
     |            @  ::::::::@:::@:::::: @:@:::::@:::::@::@@@@:@@::::@:::::@#:
   0 +----------------------------------------------------------------------->Mi
     0                                                                   1.160
```

The result of `valgrind --tool=massif --stacks=yes bin/microruby -e puts "hello world"`:

```
    KB
88.05^                                                                     :
     |                                                              @  :::#:::
     |                                                       :::::::@:::::#:::
     |                                                    ::::: ::: @:::::#:::
     |                                      :@@:@@:@@:@::::: :: ::: @:::::#:::
     |                                  :::::@ :@@:@ :@::::: :: ::: @:::::#:::
     |                       :@@:@@:::::::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @@@:::::::::@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
     |            @  :: : :: :@ :@ :: : ::: :@ :@@:@ :@::::: :: ::: @:::::#:::
   0 +----------------------------------------------------------------------->Mi
     0                                                                   1.174
```

If you use the cross-compilation tool-chain of Arm for example, you'll be able to link `libmruby.a` to a binary that compiles Ruby script on running Cortex microcontrollers


## Future work

- mrbc_context: it is a structure that stores some status like symbols to take over from the previous compilation of Ruby script. MicroRuby has been introduced picorbc_context structure which is a typedef of mrbc_context though, implementation is not enough yet. Implementing "context" contains difficult problems to make decisions that are points of demarcation between mrb_status and the others. I'm working on that issue carefully now
- microirb: it will be implemented by taking advantage of picorbc_context
- Syntax: some syntax which is supposed be implemented like keyword argument has not been implemented yet

## Conclusion

MicroRuby consumes 35% less memory than mruby to execute `puts "hello world"`.
We are now almost ready to make an mruby application on one-chip microcontrollers that compiles Ruby on the fly just like PRK Firmware does.
People will be able to make Ruby IoT applications without compilation-tool-chain soon.

## Acknowledgements

I would like to thank Matz for his mentorship.
This project is supported by Ruby Association and Monstarlab.