# PalmReaderPro

Upload a photo of one open palm to see the lines the app detected and explore their interpretations in traditional Vedic palmistry. The preview marks detected features so you can see what the reading is based on.

**Try the live app.** [Open Palm Reader on Hugging Face](https://huggingface.co/spaces/abhishekahirvar/palmReader)

## Try it in a minute

1. Use a well-lit photo with the fingers, palm edges and wrist in view.
2. Upload it and run the analysis.
3. Compare the marked preview with the reading. If the app cannot identify the hand, try a new photo with less glare and a clearer background.

## How it works

MediaPipe locates the hand. A YOLO model detects palm line landmarks on the image. Python turns measurements into a traditional interpretation and draws the overlay on a separate preview. Unknown features stay unknown. If you use the optional hosted chat, the reading context and conversation text go to the inference provider.

Palmistry is a cultural practice. The app is for exploration and entertainment. [View the files used by the hosted demo](https://huggingface.co/spaces/abhishekahirvar/palmReader/tree/main)

## Engineering focus

A useful failure mode is a clear request to retake the photo. When the app cannot establish hand orientation, it stops before interpreting the lines. For deployment smoke tests, a blank image should produce that retake message.
