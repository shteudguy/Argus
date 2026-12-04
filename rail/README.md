# Side navigation and live resize

Native Windows Argus using the bundled synthetic desktop snapshot. The page is Processes, the language English, the theme dark. The desktop uses 192 DPI (200%). The application ran on a separate Windows desktop. No test window took input focus from the user.

## Side navigation

Client size 1000 × 680 logical pixels, interface zoom 100%. The original PNG files contain every physical client pixel (2000 × 1360). The summary image crops the upper-left area from each original to show the selected entry clearly.

| View | main | Revised PR | Revised PR at 1000 × 312, while scrolling |
| --- | ---: | ---: | ---: |
| Collapsed selected fill | 40 px | 40 px | 30 px |
| Expanded selected fill | 176 px | 176 px | 166 px |

The width is the number of consecutive native screenshot pixels in the selected tab’s fill divided by the desktop scale. The revised build also reported a right gutter of 0 logical pixels at normal height and 10 at short height. Sending wheel input in the short rail moved the first tab by 144 logical pixels.

## Processes resize recording

[Native resize video](resize.mp4). English, dark, 150% interface zoom. The client height stays at 312 logical pixels. The right edge moves through widths 1040 → 1210 → 1040 logical pixels. The driver reproduces the repository window probe's native sizing-loop sequence on an isolated HWND. It sends WM_ENTERSIZEMOVE, sizes the right edge, then sends WM_EXITSIZEMOVE. No physical mouse was used.

Every one of the 188 sampled native frames showed two action buttons. The table header stayed within 0 physical pixels of its starting height. Sampling averaged 21.93 fps and covered 83 distinct client widths. The MP4 uses a fixed canvas and preserves the moving window edge.

## Earlier PR build

[Visual comparison](compare.png). The earlier build was compiled from `1be46cc4`. The native layout and vitals sources are byte-identical to the reviewed head `5c6cfd07`. Both normal-height selected entries were 10 logical pixels narrower. In [the earlier recording](old-resize.mp4), 37 of 163 sampled frames showed extra process controls. The revised recording displayed two in every sampled frame. [Two frames from the earlier build](old-toolbar-switch.png).

The binary under test was built at `5b0f4685`. The published head `4ebb7ed8` differs only under `website/`. Native sources are identical.
