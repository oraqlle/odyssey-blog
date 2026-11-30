+++
title = "Diff GUI"
description = " Simple and Lightweight GUI for Viewing Diff of Two Text Files"
date = 2026-11-17
updated = 2026-11-17
draft = false

[taxonomies]
tags = ["cpp", "gui", "qt6", "qt", "tools", "utilities"]

[extra]
images = ["stacked-view.png", "split-view.png", "empty-view.png", "logo.png"]
status = "Complete"
source = "https://codeberg.org/oraqlle/diff-gui"
+++

Lightweight text difference (diff) GUI that can display differences between files in a
two different modes, *split* or *stacked*. Split shows both files line-by-line in two
side-by-side panels, having gradiant highlights to show the number of changes between
lines. Stacked shows each changed line diff on top of one another, similar to the default
view when using `git diff`. Program was built using C++ and Qt6 Framework.

## Gallery

*Stacked View - Display each diff-ed line on top of each other*
{{ image(src="stacked-view.png", alt="Stacked View - Display each diff-ed line on top of each other") }}

*Split View - Display each diff-ed line next to each other in seperate panels*
{{ image(src="split-view.png", alt="Split View - Display each diff-ed line next to each other in seperate panels") }}

*Empty View - No files are open*
{{ image(src="empty-view.png", alt="Empty View - No files are open") }}

*Logo*
{{ image(src="logo.png", alt="App Logo") }}
