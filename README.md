# Speckle Seeing

Measures atmospheric seeing from short-exposure FITS image stacks taken through a small telescope.

Source code is in a private repository. This repo hosts Windows installer downloads only.

## Download

**[Latest release →](https://github.com/geofstone/seeing-releases/releases/latest)**

Download `SpeckleSeeing-setup.exe`, run it, and follow the installer.

---

## First run — SmartScreen warning

Because this software is distributed to a small audience and is not code-signed, Windows SmartScreen will show a warning on first install. To proceed:

1. Click **More info**
2. Click **Run anyway**

This is a one-time step. Subsequent updates install silently over the existing version.

---

## Using the app

### Starting

Launch **Speckle Seeing** from the Start Menu or desktop shortcut. Your default browser will open automatically pointing at the app. A small icon will also appear in the **system tray** (bottom-right of the taskbar — you may need to click the `^` arrow to reveal it).

> The app is a local web server running on your machine. No data is sent anywhere.

### Selecting your data

Use the folder browser to navigate to the directory containing your FITS files. The **Run** button becomes active once the selected folder contains FITS images.

### Running an analysis

1. Set the **plate scale** (arcseconds per pixel) for your instrument — this persists between sessions.
2. Optionally enable **GPU** acceleration if you have a compatible NVIDIA card.
3. Click **Run**. Progress is shown as each pipeline stage completes.
4. When finished, results appear below: seeing values, FWHM measurements, quality flags, and diagnostic plots.
5. A **PDF report** is available to download from the results panel.

### Exiting

There are two ways to exit:

- **Exit button** — click the small **Exit ✕** link in the top-right corner of the browser window. The app will close immediately.
- **System tray** — right-click the Speckle Seeing icon in the system tray (bottom-right of the taskbar, behind the `^` arrow if hidden) and choose **Quit**.

Closing the browser tab or window does **not** stop the app — use one of the methods above to fully exit.

---

## Updates

When a new version is available, download and run the new `SpeckleSeeing-setup.exe`. It will upgrade the existing installation in place without requiring an uninstall first.

---

## License

© Geoff Stone. Bundled components:
- [GTK3 Runtime](https://github.com/tschoonj/GTK-for-Windows-Runtime-Environment-Installer) — LGPL
- [WeasyPrint](https://weasyprint.org) — BSD-3-Clause
