# Cinnamon Rounded Corners

![screen shot](RoundedCorners@klangman/screenshot.png)

A Cinnamon extension that allows you to round the corners of windows with custom borders and shadows

**Status: Stable.**

Also available on Cinnamon Spices:

https://cinnamon-spices.linuxmint.com/extensions/view/117 

## Installation:

<u>For the Cinnamon Spices version: </u>

1. Open `System Settings` -> `Extensions` -> `Download tab` -> `Rounded Corners`

2. Press the `Install` button on the right of the `Rounded Corners` list entry.

3. Return the the `Manage tab` select the `Rounded Corners` list entry.

4. Press the `Enable` / `+` button at the bottom of the window.

<u>For the Github version:</u>

Add a soft link to the RoundedCorners@klangman directory to your Extension folder. From the directory where you cloned this repo type:

```
ln -s $PWD/RoundedCorners@klangman/ ~/.local/share/cinnamon/extensions/RoundedCorners@klangman
```

Then follow the instructions for the Cinnamon Spices version skipping the Install step.

## Requirements

This extension requires Cinnamon 6.0 or better (i.e Mint 21.3 or better).

## Removing Theme's Rounded Corners:

Most themes round the top corners of windows themselves, and the corner effect alone can <u>not</u> square off corners that the systems Applications Theme has already rounded.

The **Theme Corners** tab in the settings can remove the theme's rounding for you. After you tick the "I understand" box, it adds an `@import` line to the top of `~/.config/gtk-3.0/gtk.css` and `~/.config/gtk-4.0/gtk.css` that loads a generated stylesheet (`rounded-corners.css` in the same folders). Turning the option off, or removing the extension, takes it out again. Please be aware that:

- It affects **every** GTK application, and every window whose title bar Cinnamon draws (such as Qt applications like VLC under X11), including windows the extension doesn't round. Those windows will have square corners.
- Applications only read gtk.css when they start, so restart open applications (and Cinnamon, for the title bars Cinnamon draws) after changing the option.
- The theme's window borders and shadows are removed too. With some themes the area for grabbing a window edge to resize it gets thinner.
- Flatpak applications are only affected if they are allowed to read those folders (i.e. `flatpak override --user --filesystem=xdg-config/gtk-3.0:ro --filesystem=xdg-config/gtk-4.0:ro`).
- If your gtk.css is a link into a theme's own files (some theme installers do this), it is left unchanged.

If you'd rather make the change yourself, add the CSS below to those files. If you already did this, there is no need to enable the option as well, and turning the option off won't remove your own CSS. It removes the title bar rounding completely so that you can use the **Rounded Corners** extension to define whatever rounding you like, even a rounding radius that is less than the themes default radius. It also removes borders.

**<u>~/.config/gtk-3.0/gtk.css</u>**

```css
/* 1. Square off the title-bars for Gtk3 applications */
headerbar, .titlebar {
    border-radius: 0px;
    border-top-left-radius: 0px;
    border-top-right-radius: 0px;
    border: none;
    box-shadow: none;
}

/* 2. Window decorations only - skip popups (combobox/menu dropdowns) and tooltips,
      whose 1px border is drawn by the decoration's box-shadow */
window.csd:not(.popup):not(tooltip),
window.csd:not(.popup):not(tooltip) > decoration,
window.solid-csd > decoration,
window.ssd > decoration,
window.ssd > decoration:backdrop {
    border-radius: 0px;
    border-top-left-radius: 0px;
    border-top-right-radius: 0px;
    box-shadow: none;
}
```

**<u>~/.config/gtk-4.0/gtk.css</u>**

```css
window {
    --window-radius: 0px;
    border-radius: 0px;
}
```

## Credits:

Developed By: Kevin Langman

The Rounded Corners effect code is borrowed from the Blur-My-Shell Gnome Extension.

The Shadow shader is 100% Claude AI generated

Claude was used to assist (speed up) development
