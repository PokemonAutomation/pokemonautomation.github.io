# Snapshot Dumper

## Program Description

Save screenshots of the video feed, at full resolution and without the overlays. This is useful to collect test images for development, or to [report a bug](../../Developer/ReportBug.md).

The screenshots are saved in the `ScreenshotDumper` folder, inside the folder where the program keeps its settings and logs. Each file is named after the time it was taken.

The program runs until you stop it. You can use the controller while it is running.

## Instructions

1. Choose how to take the screenshots in the options.
2. Start the program.

## Options

### Snapshot trigger:

- **Key Press:** Press `Page Down` while the video is focused. (Click on the video to focus it.)
- **Mouse click:** Click on the video.
- **Periodic:** Take a screenshot at a fixed interval.

### Snapshot Period (milliseconds):

Take a screenshot every this many milliseconds. This option is only shown with the "Periodic" trigger.

   > A short period fills up your disk quickly, especially with .png images.

### Image Format:

- **.png:** Exact image, large files. Use this for test images.
- **.jpg:** Compressed image, small files.


<hr>

**Discord Server:** 

[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)
