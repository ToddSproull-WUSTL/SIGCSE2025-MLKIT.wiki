iOS Workshop Instructions

* Before we get started, please make sure you have the following software installed 
    * [Android Studio](https://developer.android.com/studio)

* Download the [Android Template Application](https://github.com/digshake/SIGCSEML) and get it set up within Android Studio. The easiest way to do this is through the "Import from Version Control..." option on the Android Studio home screen. When the app is loaded for the first time it will take a couple of minutes for the necessary libraries to be downloaded.

* Add the necessary libraries to the dependencies section of the app level build.gradle file, then sync Gradle:
```
    implementation 'com.google.mlkit:face-detection:16.0.4'
    implementation 'com.google.mlkit:image-labeling:17.0.2'
    implementation 'com.google.android.gms:play-services-mlkit-face-detection:16.1.3'
    implementation 'com.google.android.gms:play-services-mlkit-text-recognition:16.1.3'
```

* Android Studio now comes with a Virtual Device pre-installed, which should work for this exercise. If you need to set up a virtual device, this can be done by going to Tools -> AVD Manager within Android Studio. Click the button to create a new device and follow the prompts. For this workshop, a Pixel 3 phone with Android API 30 is recommended. You may have to download the AndroidOS image to complete this process.



# ML Kit Exercise 1 - Text Recognition
 
The first example we will introduce is text recognition using ML Kit.

Find the empty method `onText` and replace it with the code below:

```
        val bitmap = imageHolder.drawToBitmap()

        val image = InputImage.fromBitmap(bitmap, 0)

        val recognizer = TextRecognition.getClient()

        recognizer.process(image)
                .addOnSuccessListener { visionText ->
                    for(line in visionText.textBlocks) {
                        drawBox(line.boundingBox!!, line.text, Color.BLUE, Color.GREEN)
                    }
                    toTextBox("Text Found", visionText.text)
                    toTextBox("Finished", "Text Recognition Complete")

                }
                .addOnFailureListener {
                    toTextBox("Error", "Text recognition error")
                    toTextBox("Error", it)
                }
```   

# ML Kit Exercise 2 - Image Labeling

The next exercise will demonstrate how to use Image Labeling in ML Kit.

Find the method named `onLabel` and replace it with the code below.

```
        val bitmap = imageHolder.drawToBitmap()

        val image = InputImage.fromBitmap(bitmap, 0)

        val labeler = ImageLabeling.getClient(ImageLabelerOptions.DEFAULT_OPTIONS)

        labeler.process(image)
                .addOnSuccessListener { labels ->
                    for (label in labels) {
                        val text = label.text
                        val index = label.index
                        val confidence = label.confidence
                        toTextBox("Item", text)
                        toTextBox("Index", index)
                        toTextBox("Confidence", confidence)
                        toTextBox("Finished", "Object Labelling Complete")

                    }
                }
                .addOnFailureListener {
                    toTextBox("Error", "Image label error")
                }


```

# ML Kit Exercise 3 - Face Recognition

The next exercise will demonstrate how to use Image Labeling in ML Kit.

Find the method named `onFace` and replace it with the code below.

```
val bitmap = imageHolder.drawToBitmap()

        val image = InputImage.fromBitmap(bitmap, 0)

        val options = FaceDetectorOptions.Builder()
                .setPerformanceMode(FaceDetectorOptions.PERFORMANCE_MODE_ACCURATE)
                .setLandmarkMode(FaceDetectorOptions.LANDMARK_MODE_ALL)
                .setClassificationMode(FaceDetectorOptions.CLASSIFICATION_MODE_ALL)
                .setContourMode(FaceDetectorOptions.CONTOUR_MODE_ALL)
                .build()

        val detector = FaceDetection.getClient(options)


        detector.process(image)
                .addOnSuccessListener { faces ->
                    for(face in faces) {
                        val bounds = face.boundingBox
                        val rotY = face.headEulerAngleY // Head is rotated to the right rotY degrees
                        val rotZ = face.headEulerAngleZ // Head is tilted sideways rotZ degrees

                        toTextBox("Bounds", bounds)
                        toTextBox("Angle Y", rotY)
                        toTextBox("Angle Z", rotZ)

                        val nose = face.getLandmark(FaceLandmark.NOSE_BASE)
                        addImage(nose.position.x + 10, nose.position.y - 30, bounds, -rotZ, "marx")

                        val leftEyeContour = face.getContour(FaceContour.LEFT_EYE)
                        //drawLine(leftEyeContour.points, Color.GREEN)

                        if (face.smilingProbability != Face.UNCOMPUTED_PROBABILITY) {
                            val smileProb = face.smilingProbability
                            if(smileProb > .8) {
                                toTextBox("Smiling", "Yes!")
                            } else {
                                toTextBox("Smiling", "No =(")
                            }
                        }
                    }
                    toTextBox("Finished", "Face Recognition Complete")

                }
                .addOnFailureListener {
                    toTextBox("Error", "Face detection error")
                }

```

# Adding your own images

If you want to put your own images in the app to use with ML Kit, do the following:

1. Place the image that you want to use in the "res/drawables" folder. You should see the existing images there (pic1.jpg, pic2.jpg, etc.).
2. Rename your image to use the same convention as the others. Your image should be named "picN" where N is the next integer in the sequence of pictures in the app (so the first image that you add would be called "pic5"). The extension doesn't really matter as long as it is a standard format like .jpg or .png.
3. Update the `maxIndex` variable in the code to reflect the number of images that are now available.

That's it! Try loading up some of your own images and running them through ML Kit. Do the outputs look as you expect?

# Labeling confidence

You'll notice that some of the labels that are suggested are not actually present in the images. What is a good confidence cutoff for these labels? Would it be the same for each image? Experiment with these values and talk to your neighbors to determine what works. Write code in the `onLabel` function that will omit labels below the confidence threshold that you have chosen to see the results.

# Annotating images with boxes

ML Kit does more than just locate features, it can also report the location of them. It can be useful to annotate the images with information retrieved from ML Kit to see exactly what is going on. A function `drawBox` has been provided to you that can be used to add labeled boxes to the images. Try using them to do the following:

* Draw boxes around faces. The bounding box for faces has already been provided to you, so this should be straightforward.
* Draw boxes around the pieces of text that were found. You'll have to use the [Text API](https://developers.google.com/android/reference/com/google/mlkit/vision/text/Text) to locate how the position information can be retrieved from ML Kit.

# Annotating facial contours

The facial recognition library within ML Kit provides a lot of detail about faces that have been recognized. One of the things that it can report is facial contours, like the outlines of eyes, lips, etc.

Using the [Face API](https://developers.google.com/android/reference/com/google/mlkit/vision/face/Face) and the [FaceContour API](https://developers.google.com/android/reference/com/google/mlkit/vision/face/FaceContour) extract some of the facial contours and annotate the image with them. You can use the provided `drawLine` function to assist you with this process. Feel free to experiment with different colors as you see fit.

Would it be possible to use these contours to recognize if two images contained the same person? What else might these contours be used for? Discuss with your neighbors.

# Making an image filter

The facial recognition library also provides information about facial landmarks, such as the location of the nose, eyes, ears, etc. We can use this information to impose images on top of these features to create our own image filter!

Use the [Face API](https://developers.google.com/android/reference/com/google/mlkit/vision/face/Face) and the [FaceLandmark API](https://developers.google.com/android/reference/com/google/mlkit/vision/face/FaceLandmark) to extract data about the location of various facial landmarks. Then, use the provided `addImage` function to place the image of your choice on top of these landmarks to create your filter.

Some hints:

* You can add as many images as you want by repeatedly calling this function, once per image that you want to add. To reset the image use the "Next" and "Previous" buttons to reload the image.
* The rotation of the image being placed can be determined using information from MLKit, but you'll have to determine which axis to use. Be aware that Android rotates images in the opposite direction than what MLKit reports, so you may need to negate the rotation to get it to work.
* To select an image you simply need to pass in the name of the image without the extension (i.e. "marx" will pull the Groucho Marx glasses). If you want to include your own images, you need to put them in the res/drawables folder first.
* You may need to "shift" the images a little bit to get them to fit correctly. Using magic numbers to accomplish will work but is not the cleanest way to go about it. Consider how you might use some more sophisticated arithmetic to compute the exact positioning of the images.

For additional fun you can use facial classification to apply different filters based on the state of the face being modified. For example, you could apply one filter if the face is smiling and another filter if it is not.

Use the [Face API](https://developers.google.com/android/reference/com/google/mlkit/vision/face/Face) to access the classification information and update your filters accordingly!

# Using the camera

Code to interact with the camera has already been provided to you. If you're using the camera on the emulator, you'll likely see a simulated environment instead of an actual camera feed. If your laptop has a webcam, you can set up the emulator to use that instead by doing the following:

1. Go to Tools -> AVD Manager
2. Click the "Edit" button next to the emulator that you are using.
3. Click the "Show Advanced Settings" button.
4. In the "Camera" section change one or both of the cameras to use your webcam.

Note that webcam support is notoriously fickle. It flat out does not work on some laptops. We will be happy to help you debug a little bit, but if you're having a lot of trouble with this then your best bet is to install the app onto an actual Android device instead.

# Installing your app onto a device

Once you are finished modifying the code, you can install this app on your own device so that you can go show it off to all of your friends and colleagues. To do this, you first need to enable [Developer Mode and USB Debugging](https://developer.android.com/studio/debug/dev-options). Once you have done that, simply plug your phone into your computer with a USB cable. Select your device from the drop down box at the top of Android studio and run the app as normal. Your app should now be on your phone!