# JavaScript tools for text editors and video workers

I maintain two independent forks of archived projects. You can try the text example in your browser or test the FFmpeg binary on your machine.

## [Grapheme Patch](https://github.com/Zhang159515/grapheme-patch)

**[See a two-edit conflict](https://zhang159515.github.io/grapheme-patch/#conflict)** · [Compare emoji](https://zhang159515.github.io/grapheme-patch/) · [中文说明](https://github.com/Zhang159515/grapheme-patch/blob/master/README.zh-CN.md)

A colleague changes a contact name while you edit both the deadline and the contact. Strict replay spots the conflict in the second edit and keeps the entire receiving draft, including its original deadline. In the sample, select **Restore original** (恢复为修改前) to see both edits succeed.

[Recover saved patches](https://github.com/Zhang159515/grapheme-patch#recover-saved-patches) · [Regression tests](https://github.com/Zhang159515/grapheme-patch/tree/master/test)

## [Fluent FFmpeg Compat](https://github.com/Zhang159515/fluent-ffmpeg-compat)

**[Why can a listed encoder fail?](https://github.com/Zhang159515/fluent-ffmpeg-compat#test-a-video-encoder)** · [Filter comparison](https://github.com/Zhang159515/fluent-ffmpeg-compat#reproduce-the-comparison) · [中文说明](https://github.com/Zhang159515/fluent-ffmpeg-compat/blob/master/README.zh-CN.md)

Test one synthetic video frame without a sample file. In an empty directory with Node.js, npm and FFmpeg on your PATH, this command downloads a pinned GitHub snapshot and its dependencies into npm’s cache and runs the check.

```sh
npm exec --yes --ignore-scripts --package=https://codeload.github.com/Zhang159515/fluent-ffmpeg-compat/tar.gz/30b22550556f9377ebdbd179b143ad307458e41c -- ffmpeg-compat --probe-video rawvideo
```

With Node.js 24, npm 11 and FFmpeg 9.0 on macOS, the result was `PASSED   rawvideo 320x240 at 25 fps | 115200 bytes`. This checks one encoder and one configuration. For a real input video, try the [streaming thumbnail example](https://github.com/Zhang159515/fluent-ffmpeg-compat/blob/master/examples/thumbnail.js).
