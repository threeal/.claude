---
name: capture-device-conventions
description: Conventions for choosing which camera or microphone a task uses, such as leaving a connected iPhone alone on macOS. TRIGGER - a task needs a camera or microphone, such as running or testing an app that captures video or audio, recording with a tool like `ffmpeg`, or picking a capture device by name or index.
---

## Leave a Connected iPhone Alone on macOS

On macOS, Continuity Camera lists a nearby iPhone as a camera and microphone for any app, usually under a name containing "iPhone". Treat those devices as unavailable unless the user says to use them. When nothing else fits, say so and ask whether to use the iPhone instead of using it.
Why: the phone is the user's own device, not one set aside for the task, so using it takes something they didn't offer.
