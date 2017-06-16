# What is template?
It's just some text you write outside of the book and you can easily add them to the book by using `{templateid}`.
So it can be easier for you to edit as well as reuse it faster without copy/paste page to page.

#How to create a template?
It's really easy.

There is a folder named `template` in plugin's folder. You just have to create a new `.yml` file with whatever name you want. The name of the file doesn't matter. Then in that file, you will start write the template.
```
theId: 
- Line 1
- Line 2
```
Something similar to that is a template with id is `theId` and text is like those. You can create as many templates as you want in 1 file.

And then to use it, in anywhere in the book, just put `{theId}` and done. That `{theId}` will automatically be converted to the real template's text.