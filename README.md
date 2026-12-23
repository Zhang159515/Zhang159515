# JavaScript tools for text editors and video workers

I maintain two independent forks of archived libraries. Both demos run in your browser without signing in or installing software.

- **[Try an emoji diff](https://zhang159515.github.io/grapheme-patch/)** · See what changes when 👩🏻‍💻 becomes 👩🏽‍💻.
- **[Find missing FFmpeg filters](https://zhang159515.github.io/fluent-ffmpeg-compat/)** · Compare two parsers on a sample or paste your own filter list. [中文演示](https://zhang159515.github.io/fluent-ffmpeg-compat/#zh)

## [Grapheme Patch](https://github.com/Zhang159515/grapheme-patch)

Changing 🅱 to 🅰 can make the original JavaScript version of diff-match-patch throw `URIError: URI malformed` during export. [See the failing case and the fix](https://github.com/Zhang159515/grapheme-patch#fix-urierror-uri-malformed-when-exporting-a-patch).

[**Try a two-edit conflict**](https://zhang159515.github.io/grapheme-patch/#conflict) · A colleague has changed the contact name. Strict replay keeps their draft, including the original deadline. Select **Restore original** to see both edits succeed.

[Recover saved patches](https://github.com/Zhang159515/grapheme-patch#recover-saved-patches) · [Regression tests](https://github.com/Zhang159515/grapheme-patch/tree/master/test) · [中文说明](https://github.com/Zhang159515/grapheme-patch/blob/master/README.zh-CN.md)

## [Fluent FFmpeg Compat](https://github.com/Zhang159515/fluent-ffmpeg-compat)

On the same FFmpeg 9.0 build, fluent-ffmpeg 2.1.3 listed **0 filters** and this fork listed **485**. [Reproduce the comparison](https://github.com/Zhang159515/fluent-ffmpeg-compat#reproduce-the-comparison) · [中文说明](https://github.com/Zhang159515/fluent-ffmpeg-compat/blob/master/README.zh-CN.md)

[Why can a listed encoder fail?](https://github.com/Zhang159515/fluent-ffmpeg-compat#test-a-video-encoder) · [Detect when `mpeg1video` changes 120 fps to 60 fps](https://github.com/Zhang159515/fluent-ffmpeg-compat#when-ffmpeg-changes-the-frame-rate)

Test one synthetic frame with Node.js, npm and FFmpeg on your PATH. Run this in an empty directory. It downloads a pinned GitHub snapshot and dependencies to npm’s cache.

```sh
npm exec --yes --ignore-scripts --package=https://codeload.github.com/Zhang159515/fluent-ffmpeg-compat/tar.gz/c2dcc45a868630e9c8d8779285c8e0f14d9808fa -- ffmpeg-compat --probe-video rawvideo
```

With Node.js 24, npm 11 and FFmpeg 9.0 on macOS, the result was `PASSED   rawvideo 320x240 at 25 fps | 115200 bytes`. This checks one encoder and one configuration. For a real input video, try the [streaming thumbnail example](https://github.com/Zhang159515/fluent-ffmpeg-compat/blob/master/examples/thumbnail.js).
