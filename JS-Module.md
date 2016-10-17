When emscripten bundles the JavaScript library it wraps the code in what is referred to as a Module in the emscripten terminology.

The problem is that some of the JavaScript code injected during this phase tries to figure out the type of the JavaScript runtime environment it is run in (browser, Node.js, ...), which is problematic when using the resulting JS source code with Webpack (which is run by Node.js, but can produce JS bundles for all kinds of environment).

The solution is to explicitly define the intended target runtime environment in a piece of JS code that will be prepended to the emscripten module:

    var Module = {
      'ENVIRONMENT':'WEB'
    }

Then call emcc with the --pre-js parameter set to the file containing the above code:

    --pre-js pre.js
