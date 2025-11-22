---
title: "Fixing GPU Screen Recorder with Claude Code"
date: 2025-10-04
author: "Theodoros Orfanidis"
tags: ["linux", "claude-code", "pipewire", "c"]
draft: false
---

Regardless of what you think of LLMs, I find them great for navigating
completely new and unknown code. I recently encountered a bug in [GPU Screen Recorder](https://flathub.org/en/apps/com.dec05eba.gpu_screen_recorder), a
fantastic low-overhead app to capture a video of your screen on your Linux
desktop which also supports Wayland.

## The issue

Generally, the app works perfectly and I have been using it for months without
issues. However, one of the recent updates broke screen capture. Capturing the
whole desktop still worked fine, but selecting a specific window resulted in a
video with the right dimensions, and the window taking up only half of the frame
width. It seemed as if the window width was scaled down to 50%, while preserving
its height.

## Investigation

I haven't written a single line of C code for years, but the bug seemed to be pretty simple. This seemed to be the perfect use case for Claude Code. Instead of me diving into the code and trying to figure out how it works, I asked Claude to help me investigate the issue.

I described the issue in detail and Claude started looking into it. It found a TODO comment which seemed to be a good lead:
```c
// TODO: Handle region crop
```
It suggested a patch, and I compiled and ran the program. Unfortunately, it didn't fix the issue.

I reported back to Claude, explaining that the issue persisted. Claude then suggested adding some debug output, so I tried again:
```
gsr debug: pipewire format size: 3440x1440, crop.valid: 1
gsr debug: pipewire crop region: 0,0 1760x1440
gsr debug: portal capture - capture_size: 1760x1440, pipewire_data.region: 0,0 1760x1440, output_size: 1760x1440, texture_size: 1760x1440
```
That was what helped Claude to identify the issue. The TL;DR is that pipewire seems to pass the whole desktop into the capture portal, but the program thought it was already cropped correctly. The final fix was really small ([commit here](https://git.dec05eba.com/gpu-screen-recorder/commit/?id=c60783fdcb7523b696cd96d1714e27c81dfe1dc1)).
