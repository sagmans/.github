# sagmans brand

The sagmans logo is a wave of seven bars, one bar for each letter of
"sagmans". The bars have the same size and round ends. Their centres follow
one sine period, so the mark reads as a sound wave and as a line of type. It
is monochrome: black, white, and no other colour. Every file uses the same
path. Only the crop, the fill colour and the background change.

| File | Use |
| --- | --- |
| [`mark.svg`](mark.svg) | Black mark on a clear background. Use it on light surfaces. |
| [`mark-white.svg`](mark-white.svg) | White mark on a clear background. Use it on dark surfaces. |
| [`avatar.svg`](avatar.svg) | Square white tile with a black mark. Use it as a profile picture. |
| [`avatar-500.png`](avatar-500.png) | 500 × 500 PNG of `avatar.svg`. Upload it as the GitHub organisation avatar. |
| [`favicon.svg`](favicon.svg) | Rounded black tile with a tighter crop. Use it as a browser icon. It stays black on purpose: the white avatar is only for profile pictures. |

## Rules

- Do not add colour, gradients, shadows, or outlines.
- Keep clear space around the mark. Make it at least one bar width. The mark
  files hold only half a bar of space, so add the rest around them.
- Do not stretch the mark. Scale it only with its aspect ratio.
- Do not change the number of bars, their spacing, or the wave.
- Make changes in this folder first. `sagmans.com` keeps a copy of the
  favicon and mark, so copy changes there after you edit them here.

## Export the PNG again

The PNG comes from `avatar.svg`. Render it with headless Chrome. Then make
sure that the result is 500 × 500 pixels.

```sh
printf '<body style="margin:0"><img src="%s" width="500" height="500" style="display:block">' \
  "file://$PWD/brand/avatar.svg" > /tmp/avatar.html
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --hide-scrollbars --window-size=500,500 \
  --screenshot="$PWD/brand/avatar-500.png" file:///tmp/avatar.html
```
