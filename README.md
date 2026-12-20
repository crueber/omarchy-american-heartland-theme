# American Heartland for Omarchy

Four native 4K painted scenes celebrating traditional American exceptionalism — from the candlelit calm of Independence Hall to the molten roar of a Pittsburgh steel forge, a twilight Cascade fire lookout, and the vaulted reading room of the Library of Congress. Three scenes open with silent native 4K animated intros that land cleanly on the exact still, while Pittsburgh Steel Forge flows continuously as a seamless native 4K ambient loop.

▶ **[Watch all 4 animations live at once](https://crueber.github.io/omarchy-american-heartland-theme/)** (interactive 2×2 live gallery with click-to-expand native 4K lightbox)

![All four scenes of American Heartland for Omarchy](screenshots/american-heartland.webp)

## Scenes

| Wallpaper | Animation |
| --- | --- |
| [Independence Chamber](backgrounds/1-independence-chamber.webp) | [Intro: Three tallow candles kindle one by one in the brass candelabrum, casting warm golden light across green baize, parchment scrolls, silver inkstand, and quill.](backgrounds/intros/1-independence-chamber.mp4) |
| [Pittsburgh Steel Forge](backgrounds/2-pittsburgh-forge.webp) | [Seamless loop: Molten amber steel pours continuously into the suspended ladle as illuminated steam rises and sparks scatter beneath dark riveted iron trusses.](backgrounds/loops/2-pittsburgh-forge.mp4) |
| [Cascade Fire Lookout](backgrounds/3-cascade-fire-lookout.webp) | [Intro: A Pacific Northwest lookout cabin warms to inviting amber lantern glow atop a granite crag while evening mist drifts quietly across evergreen valleys.](backgrounds/intros/3-cascade-fire-lookout.mp4) |
| [Library of Congress Rotunda](backgrounds/4-library-of-congress-rotunda.webp) | [Intro: Concentric rows of emerald-glass and brass banker's lamps illuminate in gentle waves across dark mahogany desks inside the soaring Beaux-Arts reading room.](backgrounds/intros/4-library-of-congress-rotunda.mp4) |

## Desktop Preview

![American Heartland theme desktop preview](preview.png)

## Use the theme

Install directly with Omarchy:

```sh
omarchy theme install https://github.com/crueber/omarchy-american-heartland-theme
omarchy theme set "American Heartland"
```

Or install from a local clone:

```sh
ln -sT "$PWD" ~/.config/omarchy/themes/american-heartland
omarchy theme set "American Heartland"
```

To choose a scene, press `Super + Ctrl + Space`. To play the next intro, run:

```sh
omarchy theme bg next
```

If intros are off, enable them before you change scenes:

```sh
omarchy theme bg intro enable
```

## Palette

The [palette](colors.toml) harmonizes all four chapters of the theme: antique parchment text `#eee4cf` sits over deep Federal navy `#141820` for a contrast ratio of **14.08:1**. The active window border gradients from tallow & filament gold `#e6b960` to Cascade alpine teal `#75bcb6`. Independence baize `#2a3f36` highlights selected text (`8.93:1` contrast), while colonial crimson `#df7768`, molten forge amber `#e59354`, banker's lamp emerald `#7fbe8c`, blueprint blue `#84aed8`, twilight dusk rose `#c994b4`, and oiled mahogany `#bc8c60` round out the terminal colors.

## Disclaimer

The wallpapers and animated intro/loop scenes were created with generative AI artwork tools for personal desktop customization; the theme configuration and documentation are released under the [MIT License](LICENSE).
