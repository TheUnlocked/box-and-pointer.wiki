# Setup
First, [download the latest box-and-pointer release](https://github.com/TheUnlocked/box-and-pointer/releases).

You need to include three things in the `<head>` of your web page in order for the `<box-and-pointer>` tag to work.
1. You need a `<script>` tag referencing `jsplumb.js`. You might get this by downloading the file from [the repository](https://github.com/jsplumb/jsplumb/tree/master/dist/js), or by fetching it from [a CDN](https://cdnjs.com/libraries/jsPlumb). The `.min.js` version is recommended.
2. You need a `<link>` tag referencing `box-and-pointer.css`, which is included in the release. The `<link>` element _must_ have `id="box-and-pointer-style"`.
3. You need another `<script>` tag referencing `box-and-pointer.js`, which is included in the release. The `<script>` tag _must_ have `type="module"`.

An example of including these three tags might look like this:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/jsPlumb/2.11.2/js/jsplumb.min.js"></script>
<link id="box-and-pointer-style" rel="stylesheet" href="./box-and-pointer/box-and-pointer.css" />
<script src="./box-and-pointer/box-and-pointer.js" type="module"></script>
```

# Usage

_todo_