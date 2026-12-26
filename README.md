# montrer

This repo is for tracking any issues and user feedback for the `montrer` app, while it is still closed source (I plan to open-source it): https://montrer.org

Note that I will write exams in February 2027, so I will be slow to reply before March 2027. Feel free to create issues for any bugs and unexpected behavior you encounter (slow performance is also a bug!). Or use it for feature requests, although I might be very restrictive of what I will eventually put into `montrer`, but glad to still hear from your ideas.

## Future Features

Note that the app is currently still in its early alpha, although it already contains a LOT of features. Some features I still work on or have planned:
- Not only 100% SVG support for display, but also for _editing_ vector graphics. E.g. gradients (already possible, even freeform gradients like Illustrator) etc.
  - Layer blending modes (e.g. "Multiply", "Lighten" etc.)
  - Filters like Gaussian blur, Curves, Levels, etc. Not planned is RAW images editing support
- Video support (.mp4, other formats as well?)
- PDF export & printing (including notes)
- File migrations of old schema files such that we can open presentations created with older versions of `montrer`.
- Agents should be able to write iFrames with custom HTML into the presentation and also let users interact with them and hook into the normal presentation flow (when the user clicks on `Next slide`). Hot-reloading of this via Vite. And support TypeScript.
- Animations beyond morph transitions, e.g. to show individual elements one after the other on a slide or to highlight parts with an underline, backdrop etc.
- Optionally some features where users can download an open-source AI model and use that to select only the foreground objects.
- (Brushes to paint)
