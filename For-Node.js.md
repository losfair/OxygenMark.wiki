OxygenMark for Node.js is an independent package - it means you do not need to have libOxygenMark built and installed on your system.

You can install OxygenMark for Node.js directly using npm:

    npm install oxygenmark

In your code `test.js`:

    const om = require("oxygenmark");
    var doc = new om();
    doc.loadFile("test.omt", {"text": "Hello node!"});
    console.log(doc.render());
    doc.destroy();

Let's write a simple template as `test.omt`:

    p => [text]

Run:

    node test.js

And get `test.omt` rendered!