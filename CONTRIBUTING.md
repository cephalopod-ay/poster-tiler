# Contributing

Thanks for helping. Bug reports, ideas and code are all welcome.

## Report a problem or suggest something

[Open an issue](https://github.com/cephalopod-ay/poster-tiler/issues/new/choose). For a bug, say
which browser and computer you use, and the paper and settings you chose.

**Issues are public.** Please don't attach private photos. If the problem also happens with the
sample picture, or with a photo you don't mind sharing, use that one.

Reports from Safari and Windows, and from real printed posters, are especially useful.

## Change the code

For anything bigger than a small fix, please open an issue first so we can agree on the idea before
you spend time on it.

1. Fork the repository and make a branch.
2. Edit `index.html`. There is nothing to install or build: open the file in a browser and reload
   it after each change.
3. Check your change (see below).
4. Open a pull request that says what changed and why. For a visible change, add a screenshot.

### Ground rules

- **One file.** The app stays a single `index.html` that people can download and double-click.
- **No libraries and no build step.** Plain HTML, CSS and JavaScript.
- **Nothing leaves the computer.** No network requests, forms, WebRTC, or links and redirects that
  carry data. The `Content-Security-Policy` line at the top of the file stays as it is, but it
  can't block all of these, so every change is checked for them.
- **The preview and the PDF must match.** Both are drawn from the same `layout()` and `tiles()`
  functions. Change the layout there, not in only one of them.
- **Inches inside.** Every length is stored in inches. Millimeters are only for showing and typing.

### Before you open a pull request

- Try it in at least two browsers, and say which ones.
- Save a PDF that needs four or more sheets. Check that the page size is right, the overlap shows
  the same strip on both sheets, and the guides sit inside the overlap.
- Switch between **in** and **mm**, and try a narrow window and dark mode.

## License

By contributing, you agree that your contribution is shared under the project's
[MIT license](LICENSE).
