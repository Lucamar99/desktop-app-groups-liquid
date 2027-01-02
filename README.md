# Desktop App Groups Liquid

**Lightweight and stutter-free.** Group your desktop icons into folders
that open in a smooth popup beside the group, like Start menu folders --
with a real Liquid Glass material, search across all groups, and themes.
Drag one app onto another to make a group, then click the group (or just
hover over it) to open it.

![A group open in the Liquid Glass popup, with the live wallpaper showing through the clear centre and refracting at the rim](screenshots/popup.png)

This is a [Windhawk](https://windhawk.net/) mod, forked from
[Desktop App Groups](https://github.com/Markc719/desktop-app-groups) by
Markc719 (MIT). It exists because the original's popup animation could
stutter: every animation frame redrew the whole popup pixel by pixel in
software and rescaled the full image from scratch. This fork keeps the
same groups-as-folders model and fixes the performance first, then adds
the Liquid Glass material and the extra features below.

## Lightweight, no stutter

- The popup frame is rendered once and cached for the whole open/close
  animation; frames only scale and fade the finished image instead of
  redrawing every icon, label and shadow each time.
- Visible icons and labels (plus one extra row) are preloaded before the
  animation starts, so nothing loads mid-animation.
- Text and symbol masks are cached; blending and scaling use fast paths
  with reused buffers and no per-frame allocations.
- In internal micro-benchmarks of the changed drawing code, image
  scaling measured about 2.8x faster and popup-style painting about
  1.7-1.8x faster than the original code paths. The bigger win in
  practice is the cached frame: the animation itself does almost no
  drawing work.
- One self-contained file, no extra processes, no background service.
  The mod only runs inside Explorer, like the original.

## Liquid Glass, done properly

The default theme is a Liquid Glass material modelled on Apple's design
guidance:

- **Real refraction at the rim.** Just before the popup opens, the
  background behind it is captured in memory and bent at the rim like a
  lens, with a fresnel rim light, a specular highlight that follows the
  mouse, and colours sampled from your actual wallpaper.
- **Clear centre, live background.** The middle of the popup is clear
  glass with only a whisper of adaptive dimming -- no visible tone
  step against the desktop -- so the real background shows through
  sharp and keeps moving: video, animated wallpapers and windows
  behind the popup stay alive inside the glass. Labels carry a soft
  shadow, like desktop icon labels, to stay readable on bright
  wallpapers.
- **Regular glass where you read.** The gear settings panel uses the
  frosted Regular variant with a stronger adaptive veil, so small text
  stays readable over any background. The search window sits in between.
- **Materialize, don't fade.** Opening modulates the lensing itself
  (the Liquid Apple animation morphs from the group icon with a gel-like
  flex and a glow from the icon), and the material adapts its shadow,
  veil and highlights to how busy the background is.
- An intensity setting (light / medium / strong) controls the lens bend,
  chromatic fringe and rim light.

**Privacy:** the background capture exists only in memory while a popup,
panel or search window is open. It is never saved to disk, logged or
sent anywhere, and it is freed when the window closes. If the capture
fails, or Windows transparency is off, the mod falls back to a frosted
acrylic look; high contrast themes never use refraction.

![Group icons on the desktop in the Liquid Glass icon style](screenshots/group-icons.png)

## What's different from Desktop App Groups

- **Performance:** cached animation frames, preloaded icons, cached
  masks, faster blending/scaling (see above).
- **Themes:** Liquid Glass (default), Automatic (the classic look), Dark
  glass, Light glass, Solid, Neon outline and Gradient, plus a popup
  corner-radius setting. Group colours are respected; themes never apply
  with a high contrast theme.
- **10 group icon styles:** Liquid Glass (default, layered like Apple's
  app icons), Liquid Glass clear, Liquid Glass dark, Classic, Dark
  glass, Circle, Full colour, Neon outline, Stack and Glass folder,
  with an optional app-count badge (on by default).
- **5 opening animations:** Liquid Apple (default), Grow from the icon,
  Spring, Soft fade and Morph from the icon. Closing plays them in
  reverse; Windows' reduced-motion setting is respected.
- **Search across all groups:** press Ctrl+F on the desktop or in an
  open popup, type, and launch with Enter. Recent apps show first when
  the box is empty. An optional global hotkey (Ctrl+Alt+Space, off by
  default) opens the search from anywhere.
- **Group actions** in the gear panel: duplicate a group, dissolve it
  back onto the desktop (with confirmation), or add files with a picker.

Everything else works as in the original: create groups by dragging,
click/double-click/hover to open, scroll big groups, icon grid or list
view, add apps by dropping, rearrange inside the popup, drag an app out
to remove it, rename, shell context menus, per-group colours and
settings, and other desktop folders in the same popup if you turn that
on. The interface is translated into the same 14 languages as the
original; the new settings and search/actions strings are currently in
English and Italian, with English shown for other languages.

![The gear settings panel in frosted Regular glass, with small text readable over the wallpaper](screenshots/settings.png)

## Installing with Windhawk

1. Install [Windhawk](https://windhawk.net/) if you don't have it yet.
2. In Windhawk, open **Explore** and search for
   **Desktop App Groups Liquid**, then click **Install**.
3. Drag one desktop icon onto another to create your first group.

Until the mod is accepted into the official catalog, you can also
install it manually: in Windhawk choose **Create a new mod**, replace
the example code with
[`mods/desktop-app-groups-liquid.wh.cpp`](mods/desktop-app-groups-liquid.wh.cpp)
from this repository, and click **Compile mod**.

Made for Windows 11 (x86-64).

## Migrating from Desktop App Groups

**Do not keep both mods enabled at the same time** -- they would both
try to manage the same groups. Your groups themselves are ordinary
folders on the desktop, so they carry over:

1. In the original Desktop App Groups, turn on "Keep group data inside
   the group folders (for syncing)" in its Settings tab, and wait a few
   seconds. This moves each group's app order, settings and group
   status into the hidden `desktop.ini` inside its folder.
2. Disable the original mod (don't uninstall it yet, so you can go
   back).
3. Install and enable Desktop App Groups Liquid, then turn on the same
   "Keep group data inside the group folders" setting in its Settings
   tab. Your groups are recognised with their order and settings.
4. Re-apply any general settings you had changed (open with, hover
   times, rows, and so on): a new mod starts from its own defaults,
   which here are the Liquid Glass theme, Liquid Apple animation and
   Liquid Glass icon style.
5. Once everything looks right, you can uninstall the original. To roll
   back instead, disable this mod and re-enable the original; the group
   data is still in the folders.

## How groups are stored

A group is an ordinary folder on your desktop with your shortcuts in it,
so if you uninstall the mod, nothing is lost. Inside it are two hidden
files that Windows needs to show the group's icon: the icon itself and a
`desktop.ini` that points to it.

Each group's own data (that it's a group, your app order and the group's
own settings) is kept in Windhawk's storage on this PC by default. With
"Keep group data inside the group folders" on, it is kept in each
group's `desktop.ini` instead, so it travels with the folder when your
desktop is synced, copied or backed up.

## Credits and license

Fork of [Desktop App Groups](https://github.com/Markc719/desktop-app-groups)
by Markc719, used under the MIT license; the original mod's design,
group model and most of its code are his. Liquid Glass material and
performance work, themes, icon styles, animations, search and group
actions were added in this fork by Lucamar99. Liquid Glass is a design
language by Apple; this mod is an independent implementation for Windows
and is not affiliated with Apple.

Licensed under the [MIT License](LICENSE).
