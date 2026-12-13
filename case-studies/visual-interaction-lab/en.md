# Visual Interaction Lab

[العربية](ar.md) · [English](en.md) · [Türkçe](tr.md)

This computer vision lab lets you analyze facial expressions, recognize hand gestures, detect masks and estimate apparent age from images or video. The face and hand modes also accept camera input with your permission.

[English project page](https://yahyaalali.com/en/academic-projects/visual-interaction-lab/) · [Open the web lab](https://visual-interaction-lab-preview.pages.dev/?lang=en)

## Visual identity

<img src="images/project-mark.svg" alt="Visual Interaction Lab mark" width="96" />

Four corners frame the detection field and a V-shaped path connects two points. The mark represents locating features in an image and following them across frames.

## How to use the lab

1. **Choose your media** — Start with an image or local video. Face and hand modes can also use the camera with permission.
2. **Select an analysis** — Choose expressions, gestures, masks or apparent age.
3. **Inspect the result** — Review the landmarks, classification or estimate shown by that mode.

## How to read the analysis results

The generated educational images display the actual analysis output for those samples.

### Facial expression analysis

Each analyzed face has seven raw scores displayed to five decimal places. The largest score determines the leading class. Scores can be negative. They are model outputs, with no percentage conversion. In a photo you can show all detected face boxes and score up to five faces. Expression video samples the selected face.

**How to try it** Open Facial expressions, choose a photo and turn on landmarks before analyzing. For a group photo, enable multiple-face expression analysis and select a face in the results to read its scores.

<img src="images/face-landmarks.webp" alt="Adult male face with eye, nose-tip and mouth-corner landmarks in a facial expression analysis example" width="600" />

The numbers identify the five facial landmarks. The list highlights the class with the highest score for this image.

1. Right and left eyes · 2. Nose tip · 3. Corners of the mouth

| Expression | Raw score |
| --- | ---: |
| Anger | −2.77882 |
| Disgust | −3.48323 |
| Fear | −3.50371 |
| Happiness | **9.98153** |
| Neutral | 5.51962 |
| Sadness | 0.43052 |
| Surprise | 1.81601 |

### Hand gesture recognition

The lab displays 21 hand landmarks and reports when it recognizes a gesture or the gesture is unknown. An experimental OK sign is also available. Pointer movement, clicks and scrolling stay inside the preview.

**How to try it** Open Hand gestures and analyze an image with a clear view of a hand. With video or camera, enable the hand motion preview. Point up to move, raise your thumb to click, and move an open palm to scroll within the preview.

<img src="images/hand-gesture.webp" alt="Adult man’s hand making a victory sign with wrist and finger landmarks" width="600" />

The victory-sign sample shows how landmarks connect the wrist, joints and fingertips.

Open palm · Fist · Pointing up · Victory · Thumbs up

### Mask detection and wearing analysis

Mask presence and the experimental mask-wearing lab are separate. The experimental still-image mode explores eight classes, no mask, correct coverage, below the nose, at the chin, hanging from one ear, on the nose tip, on the forehead, and folded above the chin. It fell short of its validation criterion.

**How to try it** Open Mask analysis, enable the mode for this session, then choose an image or video. Review the label for each face and the summary counts.

<img src="images/mask-detection.webp" alt="Man wearing a face mask with a detected-face box in the mask analysis example" width="600" />

The lab classified mask presence for the detected face. The counts appear below the image.

| Mask detection outcome | Faces |
| --- | ---: |
| Mask | 1 |
| No mask | 0 |
| Uncertain | 0 |

### Apparent age estimation

YuNet locates a face, then MiVOLO v2 estimates its apparent age from the face crop. The result describes how old the face looks in the image and is affected by lighting and angle. In a group photo you can request estimates for up to five faces and inspect each result with its face.

**How to try it** Open Apparent age estimation, enable it for the session, choose an image and run analysis. Use a batch to compare separate photos or video to inspect sampled frames.

<img src="images/apparent-age.webp" alt="Adult male face with a detection box for apparent age estimation" width="600" />

The detection box shows the face region used for the apparent-age estimate.

**33.1** · Estimated apparent age in years

## Lab architecture

The browser release uses the same workspace as Android and Windows. Platform adapters open media, run the models and display results over the image. Images and videos you select in the web version stay in your browser for analysis.

**Image or video** — The interface prepares the media for on-device processing.

**Landmark analysis** — The detector locates the face or hand, and the selected model analyzes the sample.

**Result display** — The lab displays landmarks, scores or a class for the selected mode.

## Technologies and development

- **Interface and media** — Flutter provides the shared workspace.
- **Detection and inference** — YuNet detects faces and ONNX Runtime runs analysis models.
- **Hand landmarks** — MediaPipe extracts hand landmarks for gesture recognition.

### What has been tested?

Web checks covered photos in the expression, mask and age modes, and both images and videos in hand mode in all three languages. Expression video samples the selected face. Camera start and stop were tested with a simulated video stream.

## Questions about using the lab

**Are images and videos uploaded to a server?**

In the web version, media files stay in your browser during analysis. The browser may fetch model assets, and it asks for permission before opening the camera.

**What do facial expression scores mean?**

They are model scores for visible features in a frame. You can compare results across images, but the scores cannot establish how a person feels.

**How does the lab estimate apparent age?**

A detector locates the face, then the age model estimates apparent age in years from the cropped region. Lighting and camera angle can change the result.

## Web and device editions

The Android and Windows packages are available for private review. Open the link with an authorized Google account. The web edition is open to everyone.

The native packages are private review editions. They expose binary mask presence. The web edition also offers experimental mask-wearing classification.

- **Web** — Open the lab in your browser in Arabic, English or Turkish.
- **Android** — A signed APK for ARM64 devices. Open the file to install the app. Android may ask for permission to install from that source.
- **Windows** — A portable ZIP for Windows x64. Extract the entire archive, keep its files together and open VisualInteractionLab.exe in the extracted folder. The unsigned executable may trigger a warning.

## Request access to the source code

The source is held in a private repository. Use the contact page to send your GitHub username and the purpose of your review. The owner reviews access requests individually.

[Send an access request](https://yahyaalali.com/en/contact/) · [Back to the project index](../../README.md)
