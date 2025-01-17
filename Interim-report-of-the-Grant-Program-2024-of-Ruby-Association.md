## Summary

- Basic integration of PicoRuby compiler and mruby VM under presym build
  - We call it *MicroRuby*
- The MicroRuby executable can run like `microruby -e 'puts "Hello, World!"'`

## Submit date

January 17th, 2024

## Implementation as of today

- https://github.com/picoruby/picoruby/compare/869bf2f51f427fc3bbf109918fa6299fe61ad93f...efb7ed00c9ff929b988c6c8f8c61344102b11efa

## What we have done

- Create `picoruby-mruby` picogem in `picoruby/mrbgems`
- Create `picoruby-bin-microruby` picogem as well
- Match symbol interning by the PicoRuby compiler with interning in the mrb_state
- Hack mruby build system to make core mgems like `mruby-print` embeddable with MicroRuby
- Demystify the mruby build system and achieved a presym build for MicroRuby

## Comparison of memory consumption

```sh
valgring --tool=massif --stacks=yes bin/[mruby|microruby] -e 'puts "Hello, World!"'
```

|build|presym|peak [KB]|build_config|
|----|------|--|------------|
|mruby|no|154.8|[^1]|
|mruby|yes|133.1|[^2]|
|MicroRuby|no|119.6|[^3]|
|MicroRuby|yes|98.08|[^4]|

Figures above are measured on 64-bit Ubuntu.

They would be ~30% smaller on 32-bit systems, so running a small application, including runtime Ruby compilation, on a Raspberry Pi Pico 2 with 520 KB RAM should be feasible.

[^1]:
    ```ruby
    MRuby::Build.new do |conf|
      conf.toolchain :gcc
      conf.gem core: "mruby-bin-mruby"
      conf.gem core: "mruby-print"
      conf.disable_presym
    end
    ```

[^2]:
    ```ruby
    MRuby::Build.new do |conf|
      conf.toolchain :gcc
      conf.gem core: "mruby-bin-mruby"
      conf.gem core: "mruby-print"
    end
    ```

[^3]:
    ```ruby
    MRuby::Build.new do |conf|
      conf.toolchain :gcc
      conf.gem github: 'picoruby/mruby-compiler2'
      conf.gem github: 'picoruby/mruby-bin-mrbc2'
      conf.gem core: 'picoruby-bin-microruby'
      conf.gem core: "picoruby-mruby"
      conf.gem gemdir: "mrbgems/picoruby-mruby/lib/mruby/mrbgems/mruby-print"
      conf.disable_presym
      conf.cc.include_paths << conf.gems['picoruby-mruby'].dir + '/lib/mruby/include'
    end
    ```

[^4]:
    ```ruby
    MRuby::Build.new do |conf|
      conf.toolchain :gcc
      conf.gem github: 'picoruby/mruby-compiler2'
      conf.gem github: 'picoruby/mruby-bin-mrbc2'
      conf.gem core: 'picoruby-bin-microruby'
      conf.gem core: "picoruby-mruby"
      conf.gem gemdir: "mrbgems/picoruby-mruby/lib/mruby/mrbgems/mruby-print"
      conf.cc.include_paths << conf.gems['picoruby-mruby'].dir + '/lib/mruby/include'
    end
    ```

## Remaining tasks

(In order of priority. Unclear whether all will be completed by the end of the grant period)

- Cross-compilation for Raspberry Pi Pico 2 with basic peripheral I/O support
- STDIO support
- FAT filesystem support
- Multi-tasking support like mruby/c's rrt0
- R2P2 (MicroRuby version)
- PRK Firmware (MicroRuby version)
- `eval` support

