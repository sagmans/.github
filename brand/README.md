# sagmans brand

The sagmans logo is an SS monogram. It is monochrome: black, white, and no
other colour. Each S is one line of constant width, with two half-circle bowls
and flat ends. Every file uses the same path. Only the favicon has a
heavier line and a tighter crop, so that it stays legible at 16 px.

| File | Use |
| --- | --- |
| [`ss-mark.svg`](ss-mark.svg) | Black mark on a clear background. Use it on light surfaces. |
| [`ss-mark-white.svg`](ss-mark-white.svg) | White mark on a clear background. Use it on dark surfaces. |
| [`ss-avatar.svg`](ss-avatar.svg) | Square black tile with a white mark. Use it as a profile picture. |
| [`ss-avatar-500.png`](ss-avatar-500.png) | 500 × 500 PNG of `ss-avatar.svg`. Upload it as the GitHub organisation avatar. |
| [`ss-favicon.svg`](ss-favicon.svg) | Rounded tile with a tighter crop and a heavier line. Use it as a browser icon. |

## Rules

- Do not add colour, gradients, shadows, or outlines.
- Keep clear space around the mark. Make it at least one stroke width. The
  mark files hold only half a stroke of space, so add the rest around them.
- Do not stretch the mark. Scale it only with its aspect ratio.
- Make changes in this folder first. `sagmans.com` keeps a copy of the
  favicon and mark, so copy changes there after you edit them here.

## Export the PNG again

The PNG comes from `ss-avatar.svg`. Render it with headless Chrome. Then make
sure that the result is 500 × 500 pixels.

```sh
printf '<body style="margin:0"><img src="%s" width="500" height="500" style="display:block">' \
  "file://$PWD/brand/ss-avatar.svg" > /tmp/ss-avatar.html
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --hide-scrollbars --window-size=500,500 \
  --screenshot="$PWD/brand/ss-avatar-500.png" file:///tmp/ss-avatar.html
```
