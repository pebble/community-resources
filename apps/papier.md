---
name: Papier
creator: Norulab
license: mit
link: https://github.com/Norulab/pebble-papier
appstore: 88b952f496c0410ea3f84a84
tags:
  - watchface
---

Papier is a C watchface that draws large serif digits on a single layer. Each glyph row is stored as a bit mask. The drawing loop turns consecutive lit pixels into rectangles and scales their positions to the width of the display. The source shows how the same dial adapts to round and rectangular screens and to color and monochrome displays.

The watchface subscribes to minute ticks, follows the watch’s 12- or 24-hour setting and displays the weekday and date using system fonts. The repository includes the digit artwork’s license alongside the MIT license for the code.
