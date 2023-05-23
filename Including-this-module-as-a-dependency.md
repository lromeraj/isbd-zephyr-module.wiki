If you want to include this module as a dependency for your own application you can achieve this in two different ways:


## Using Zephyr submanifests folder (recommended)
Using this approach you don't have to create a new workspace, you just need to go to the folder where zephyr resides and create a new file named `isbd.yml` inside `zephyr/submanifests` folder:
``` yml
manifest:
  projects:
    - name: isbd
      url: https://github.com/lromeraj/isbd-zephyr-module
      path: modules/lib/isbd
      revision: main
```


## Using your own manifest
If you prefer to create a whole new workspace for your application, you must include the following inside the manifest of your `west.yml`:

``` yml

manifest:

  projects:
    - name: zephyr
      url: https://github.com/zephyrproject-rtos/zephyr
      revision: main
      path: zephyr
      west-commands: scripts/west-commands.yml
      import:
        name-allowlist:
          - cmsis

    - name: isbd
      url: https://github.com/lromeraj/isbd-zephyr-module
      path: modules/lib/isbd
      revision: main

  self:
    path: module-app
```
This is just an example to ilustrate how this module should be included.
