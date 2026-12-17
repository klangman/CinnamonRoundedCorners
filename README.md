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

The **Theme Corners** tab in the settings can remove the theme's rounding for you. After you tick the "I have read and understood the limitations described above" box, it adds an `@import` line to the top of `~/.config/gtk-3.0/gtk.css` and `~/.config/gtk-4.0/gtk.css` that loads a generated stylesheet (`rounded-corners.css` in the same folders). Please be aware that:

- It squares off the corners of **every** GTK window and every title bar Cinnamon draws (such as VLC's under X11), including windows the extension doesn't round (excluded, or not in the inclusion list).
- Applications need to be restarted for the change to take effect. Title bars drawn by Cinnamon also need a Cinnamon restart.
- Flatpak applications that draw their own title bars usually aren't affected, because by default they can't read those folders. To let all Flatpak applications read them, run `flatpak override --user --filesystem=xdg-config/gtk-3.0:ro --filesystem=xdg-config/gtk-4.0:ro` (add an application ID to the end to allow only that application). Flatpak applications whose title bars Cinnamon draws get square corners either way.
- If your gtk.css is a link into a theme's own files (some theme installers do this), it is left unchanged.
- Turning the option off, or removing the extension, takes the stylesheet out again. You will need to restart your applications, and Cinnamon, to fully restore the theme's rounding.

If you'd rather make the change yourself, add the CSS below to those files. If you already did this, there is no need to enable the option as well, and turning the option off won't remove your own CSS. It removes the title bar rounding completely so that you can use the **Rounded Corners** extension to define whatever rounding you like, even a rounding radius that is less than the themes default radius.

**<u>~/.config/gtk-3.0/gtk.css</u>**

```css
/* 1. Square off the title-bars for Gtk3 applications */
headerbar, .titlebar {
    border-radius: 0px;
    border-top-left-radius: 0px;
    border-top-right-radius: 0px;
}

/* 2. Window decorations only - popups (combobox/menu dropdowns) and tooltips
      keep the theme's rounding */
window.csd:not(.popup):not(tooltip),
window.csd:not(.popup):not(tooltip) > decoration,
window.solid-csd > decoration,
window.ssd > decoration,
window.ssd > decoration:backdrop {
    border-radius: 0px;
    border-top-left-radius: 0px;
    border-top-right-radius: 0px;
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
