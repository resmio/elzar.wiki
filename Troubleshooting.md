# Troubleshooting #

![What the hell?](https://media.giphy.com/media/3oEdv2skdKhy3VeWhW/giphy.gif)  

## Libsass bindings not found ##
    throw new Error(['`libsass` bindings not found in ', binaryPath, '. Try reinstalling `node-sass`?'].join(''));  

This normally happens when you install a new version of node, run `npm rebuild node-sass` to recompile all of your C++ addons with the new binary.  
I haven't tested but stack overflow says that you can also fix it by deleting the existing `/node_modules` directory and running `npm update`.
