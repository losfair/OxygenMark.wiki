To compile the `OxygenMark` shared library, you need to have `make` and `g++` installed.

After git cloning the repository, run `make` in it to build the binaries. Then, copy `libOxygenMark.so` to /usr/lib/ or equivalent locations.

# How to compile templates

Although you can render templates directly from source, we recommend that you compile them for better performance.

    ./Compiler test.omt test.omc

`test.omt` is the template source, and `test.omc` is the output file.

**Always compile templates yourself. Using pre-compiled templates may lead to security and stability problems.**

# Node.js SDK

You can install OxygenMark for Node.js directly using npm:

    npm install oxygenmark

In your code:

    const om = require("oxygenmark");
    var doc = new om();
    doc.loadFile("test.omt", {"text": "Hello node!"});
    console.log(doc.render());
    doc.destroy();

# Python SDK

The Python SDK library is at `OxygenMarkRenderer.py`, which requires `cffi` installed, and `libOxygenMarkRenderer.so` put in the same directory. Python 3 and 2 are both supported for now, but only Python 3 is planned to be supported in the future.

To render a compiled template:

    result = OxygenMarkRenderer.render_template("test.omc", {
        "param1": "value1"
    })
    print(result)

To render a template from source:

    result = OxygenMarkRenderer.render_template_from_source("test.omt", {
        "param1": "value1"
    })
    print(result)

# PHP SDK

See `sdk/php`. `RenderService.py` should be kept running.

# Debugging

You can test your template on [OxygenMark Demo](https://losfair.github.io/OxygenMark-Demo/).