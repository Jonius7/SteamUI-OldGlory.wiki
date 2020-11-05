This page documents the CSS Tweaks in `libraryroot.custom.css`

Steam Discussions: https://steamcommunity.com/discussions/forum/0/2451595019863406679/

## Open Chrome Tools (Dev Mode)

>What I do is copy a new shortcut to Steam, right click -> Properties. In the Target box, add -dev at the end (so it should say ...\Steam\Steam.exe" -dev)
>
>When you run Steam, you should see a CONSOLE tab, that's how you know you're in Dev mode. Then, click in the main window area and Ctrl + Shift + I to open the Chrome Dev tools.



#### Hide What's New container

```css
.libraryhome_WhatsNewContainer_gdZT7 {
  display: none !important;
}
```

#### Zoom out GameList container

```css
.gamelistbar_Container_3x1Hk {
  zoom: 75%;
}
```

#### Hide ReviewContainer

```css
.appdetailsspotlight_ReviewContainer_3LE-6 {
  display : none !important;
}
```





