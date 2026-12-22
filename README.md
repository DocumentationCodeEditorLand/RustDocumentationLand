# Land - Rust documentation

The generated `rustdoc` tree for every crate in the
[Land](https://github.com/CodeEditorLand/Land) workspace, published as one
searchable index. Each Element also publishes its own tree; this repository is
the union of all of them.

`doc/` is generated output: do not edit it by hand. Regenerate it from the Land
root:

```bash
Maintain Documentation Render --Only aggregate
```

`doc/_headers` is the Cloudflare Pages policy that lets `editor.land` embed this
tree. It is written from
`Element/Maintain/Configuration/Source/Documentation/_headers`, which is the
file to edit.
