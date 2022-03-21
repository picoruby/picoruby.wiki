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

PicoRuby, an integration of PicoRuby compiler and mruby/c VM, used be built by make.
Now it's built by mruby's build system which is written in Ruby (rake).

PicoRuby's build process looks like this:

- Build `libmruby_core.a` which consists of objects of PicoRuby compiler
- Build `picorbc` binary which doesn't depend on mruby
- Compile mruby/c's mrblib Ruby files by pirorbc
- Build `libmruby.a` which consists of objects of PicoRuby compiler and mruby/c VM
- Build two binaries: `picoruby` and `picoirb`

Both `libmruby_core.a` and `libmruby.a` don't include objects of mruby.

Because PicoRuby takes advantage of mruby's build system as it is, you can build PicoRuby by putting the code below named `picoruby.rb` in build_config of mruby which checked out 3.0.0 tag then hitting `MRUBY_CONFIG=picoruby rake`.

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

All you need to do is hitting `MRUBY_CONFIG=microruby rake` in the top directory of mruby which checked out 3.0.0 tag.

At last, 