This page documents what all the `JS Tweaks` in `fixes.txt` do.

Code examples here may not be updated, check `fixes.txt` for the latest versions



### Home Page Grid Spacing

| Original Code        | Tweaked Code        |
| -------------------- | ------------------- |
| `gridColumnGap: 16,` | `gridColumnGap: 5,` |
| `gridRowGap: 24`     | `gridRowGap: 8`     |

Controls the spacing/padding between each game image in the Home Page Grid.

This directly corresponds to the values set in `libraryroot.custom.css`

`--GridRowGap`   `--GridColumnGap`

Steam default is `24px 16px` which is way too big for my liking. I have set these to `8px 5px`

#### Why is this needed?

By changing the grid spacing in CSS only, you are changing how wide a row in the grid is, however the Steam Library still calculates off the value in the JavaScript. So you will get weird scrolling quirks where games pop off onto the next row and such.

### Increase Number of Screenshots and DLC displayed

| Original Code                    | Tweaked Code                     |
| -------------------------------- | -------------------------------- |
| `vecScreenShots.slice(0, 4).map` | `vecScreenShots.slice(0, 9).map` |
| `t = t.slice(0, 6)`              | `t = t.slice(0, 12)`             |

### DLC Manager rowHeight

### HoverPosition Fix for GameListEntry

### Scrolling Tweak (New version)

### Changing the HOME Grid Image Sizes

### Vertical Nav Bar

### Landscape Images JS Tweaks

### Stop What's New (Events) from Loading