---
name: make-videos
description: Turn a finished Shootika frame into a short video of the model moving. Use when someone asks for a video, a clip, motion or a reel of a product or of a frame, or to redo a video they do not like. Needs the Shootika connector. Not for still photos (shoot-products) or for publishing frames (review-frames).
---

# Make videos with Shootika

A video is about five seconds long and starts on a finished frame: the photo
is put in motion, for example the model stands in place or turns, or the
camera moves in on a detail. It is made from a frame the person already has,
so the product looks the way it does in that photo.

## Check that video is available

- Call `list_video_presets`. Each preset is one kind of motion, with `frames`:
  the number of frames one video uses.
- An empty list means video is not available for this store. Say so and stop.

## Pick the frame

- A video needs a ready frame of a person wearing or carrying the product.
  Find one with `list_shoots` (`status` ready), or use the frame just shot.
- A ghost mannequin frame or a product-only frame cannot be used. If that is
  all the product has, offer to shoot it on a model first (`shoot-products`).
- Show the person the frame and ask which motion they want, in plain words
  from the preset names and descriptions.

## Confirm before starting

- A video uses several frames at once. Say how many (the preset's `frames`)
  and how many the store has (`get_account`), then wait for a clear yes.
- Never start a video the person did not ask for.

## Start and wait

- Call `start_video` with the `frame_id`, the `preset` key and a `request_id`
  of your choosing. If the call has to be retried, send the same `request_id`
  so no second video is started.
- The answer comes back at once with status queued. Call `get_video` with the
  video id until the status is ready. A video usually takes about a minute, so
  expect to call it several times.
- When it is ready, give the person the video link and the preview picture.
  You cannot play the video yourself; the link is what they open.

## If they do not like it

- A ready video can be made again once with `redo_video`: same frame, same
  motion, and it uses no frames. It is on offer while the video's
  `redo_available` is true, which is for a day after the video is ready.
- A redo cannot be redone. After that, another try is a new `start_video`,
  which uses frames again, so confirm first.
- For a different motion, start a new video with another preset.

## If it fails

- A failed video gives its frames back. Tell the person what the tool said,
  in its words, and offer to try again or to use another frame.

## What a video does not do

- It is not added to the product page. The person gets a link to the video
  and uses it where they want.
- `list_videos` lists the store's videos, by frame or by product, with their
  links.
