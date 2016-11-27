# Getting Started

A simple OxygenMark template looks like this:

    head
        title => "Hello world"
    body
        div #test => [testText]
        img src="image.png" width="100%" height=[imgHeight]

Given `testText = "This is a test."` and `imgHeight = "200px"`, in whole-page mode, this template renders to:

    <!DOCTYPE html>
    <html>
        <head>
            <title>Hello world</title>
        </head>
        <head>
            <div id="test">This is a test.</div>
            <img src="image.png" width="100%" height="200px" />
        <head>
    </html>

# Indents

Only TAB is allowed for indents.