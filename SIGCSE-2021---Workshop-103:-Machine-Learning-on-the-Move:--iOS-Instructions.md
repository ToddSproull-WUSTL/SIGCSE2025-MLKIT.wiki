iOS Workshop Instructions

* Before we get started, please make sure you have the following software installed 
    * Xcode 12.3 or later
    * CocoaPods
    * [Firebase Account](https://firebase.google.com/)

* Download the [iOS ML Kit Template Application](https://research.engineering.wustl.edu/~todd/iOSMLKitDemo.zip "Instructions")

* Run the application in Xcode to make sure the app loads properly in the Xcode Simulator
* Open up the [Firebase console](https://console.firebase.google.com/) and create a new project
    * Enter a project name and click continue
    * Disable the "Enable Google Analytics for this project" selection and click Create Project
    * From the newly created project's page, under "Get started by adding Firebase to your app", select iOS
    * Enter a unique iOS Bundle ID (for example org.sigcse.mlkitworkshopYourNameHere) and click "Register App"
    * Download the GoogleService-info.plist file and click "Next"
    * Drag the GoogleService-info.plist file into your Xcode Project, below the ViewController.swift file
    * Follow the instructions below for running the pod commands from the terminal and click "Next"
        * Open up the terminal and navigate to the directory containing your Xcode project
        * Run the command ```pod init```
        * Open up the Podfile and paste in the code below the line # Pods for MLKitWorkshop
```
  pod 'GoogleMLKit/FaceDetection'
  pod 'GoogleMLKit/TextRecognition'
  pod 'GoogleMLKit/ImageLabeling'
``` 
* After saving the Podfile, run ```pod install```
* Add the initialization code specified in step four (you need to add the command  ```import MLKit``` to your ViewController.swift file.
* Open the Workshop app by clicking on the MLKitWorkshop.xcworkspace.



# ML Kit Exercise 1 - Text Recognition
 
The first example we will introduce is text recognition using ML Kit.


Find the empty method textRecognition, replace it with the code below and test out text recognition in the simulator.

```
    @IBAction func textRecognition(_ sender: Any) {
        
        //Start the spinner while beginning the text recognition process
        theSpinner.startAnimating()
        
        let textRecognizer = TextRecognizer.textRecognizer()
        let visionImage = VisionImage(image: theImage.image!)
       
        //Pass in image and print all text blocks found
        textRecognizer.process(visionImage) { result, error in
            guard error == nil, let result = result else {
                self.theSpinner.stopAnimating()
                return
            }
               
            //For each block of text found, output it to the app
            for block in result.blocks {
                let blockText = block.text
                print(blockText)
                self.theLog.text += "\(blockText)" + "\n"
            }
            
            if(result.blocks.count < 1){
               self.theLog.text += "No text found" + "\n"
            }
            //Stop the spinner
               self.theSpinner.stopAnimating()
       } //end textRecognizer Process
        
    }


```   

# ML Kit Exercise 2 - Image Labeling

The next exercise will demonstrate how to use Image Labeling in ML Kit.

Find the method named imageLabeler and replace it with the code below.

```

    @IBAction func imageLabelling(_ sender: Any) {
        
        
        theSpinner.startAnimating()
        
        //Initial VisionImage object
        let image = VisionImage(image: theImage.image!)
        
        //Set confidence option to 0.7
        let options = ImageLabelerOptions()
        options.confidenceThreshold = 0.7
        
        //Instantiate ImageLabeler with options
        let labeler = ImageLabeler.imageLabeler(options: options)
        
        //Process image in labeler
        labeler.process(image) { labels, error in
            guard error == nil, let labels = labels else { return }
            
            //Iterate through all labels and display them in app
            for label in labels {
                let labelText = label.text
                let confidence = label.confidence
                print("\(labelText), \(confidence)")
                self.theLog.text += "\(labelText), \(confidence)" + "\n"
                    self.theSpinner.stopAnimating()
                }
            }
    }


```

# ML Kit Exercise 3 - Face Recognition

 This exercise demonstrates Face Recognition in ML Kit. Find the method named faceDetection and replace it with the code below.

```
    @IBAction func faceRecognition(_ sender: Any) {
       theSpinner.startAnimating()

        
        //Setup the FaceDetector Options
        let options = FaceDetectorOptions()
        options.landmarkMode = .all
        options.classificationMode = .all
        options.performanceMode = .accurate
        options.contourMode = .all
        
        //Instantiate FaceDetector
        let faceDetector = FaceDetector.faceDetector(options: options)
        
        //Instantiate VisionImage for faceDetector
        let image = VisionImage(image: theImage.image!)
             
        //Process image
        faceDetector.process(image) { faces, error in
            guard error == nil, let faces = faces, !faces.isEmpty else {
                 self.theLog.text += "No faces detected" + "\n"
                 self.theSpinner.stopAnimating()
                 return
            }
            
            let transform = self.transformMatrix()

        
           for face in faces {

               let transformedRect = face.frame.applying(transform)
           
               //Place green rectangle around face
               UIUtilities.addRectangle(transformedRect,to: self.theImage, color: UIColor.green)

                 // If landmark detection was enabled (mouth, ears, eyes, cheeks, and
                // nose available):
               if let leftEye = face.landmark(ofType: .leftEye) {
                   let leftEyePosition = leftEye.position
                   self.theLog.text += "left eye located at \(leftEyePosition)" + "\n"
               }
               if let rightEye = face.landmark(ofType: .rightEye) {
                   let rightEyePosition = rightEye.position
                   self.theLog.text += "right eye located at \(rightEyePosition)" + "\n"
               }

       
                // If contour detection was enabled:
               if let leftEyeContour = face.contour(ofType: .leftEye) {
                   for point in leftEyeContour.points {
                    self.drawPoint(point, in: .red, transform: transform)
                  }
               }
            
            
               if let rightEyeContour = face.contour(ofType: .rightEye) {
                   for point in rightEyeContour.points {
                       self.drawPoint(point, in: .blue, transform: transform)
                   }
               }

               if face.hasSmilingProbability {
                   let smileProb = face.smilingProbability
                       self.theLog.text += "smiling probability is \(smileProb)" + "\n"
                   }
            
             //Done processing, stop the spinner
             self.theSpinner.stopAnimating()
               
           }  //end for face in faces
       }  //end faceDetector.process
       
       
    }
    

```

Finally, we need to add a few helper functions to our project. Add the following methods right below the faceRecognition method.

```
   
    private func pointFrom(_ visionPoint: VisionPoint) -> CGPoint {
       return CGPoint(x: CGFloat(visionPoint.x.floatValue), y: CGFloat(visionPoint.y.floatValue))
     }

     
     private func drawPoint(_ point: VisionPoint, in color: UIColor, transform: CGAffineTransform) {
        let transformedPoint = pointFrom(point).applying(transform);
        UIUtilities.addCircle(atPoint: transformedPoint,
                              to: theImage,
                              color: color,
                              radius: Constants.smallDotRadius)
      }
```


We have added a utility function that allows you to place images over the detected face. To use it, place the method call below the UIUtilities.addRectangle call inside of the faceRecognition method. Pass into the method a string containing the name of the image to place on top of the detected face. Below is an example using the "smile" image which is included in your project's assets.

```
   UIUtilities.addImage(transformedRect, to: self.theImage, filename: "smile")
```


# Adding your own images

If you want to put your own images in the app to use with ML Kit, do the following:

1. Place the image that you want to use in the "Assets.xcassets" folder. You should see the existing images there (0,1, 2, etc.).
2. Rename your image to use the same convention as the others. Your image should be named "N" where N is the next integer in the sequence of pictures in the app (so the first image that you add would be called "5"). The extension doesn't really matter as long as it is a standard format like .jpg or .png.
3. Update the `maxIndex` variable in the code to reflect the number of images that are now available.

That's it! Try loading up some of your own images and running them through ML Kit. Do the outputs look as you expect?


# Labeling confidence

You'll notice that some of the labels that are suggested are not actually present in the images. What is a good confidence cutoff for these labels? Would it be the same for each image? Experiment with these values and talk to your neighbors to determine what works. Write code in the `onLabel` function that will omit labels below the confidence threshold that you have chosen to see the results.


# Annotating images with boxes

ML Kit does more than just locate features, it can also report the location of them. It can be useful to annotate the images with information retrieved from ML Kit to see exactly what is going on. A function `drawBox` has been provided to you that can be used to add labeled boxes to the images. Try using them to do the following:

* Draw boxes around faces. The bounding box for faces has already been provided to you, so this should be straightforward.
* Draw boxes around the pieces of text that were found. You'll have to use the [FirebaseVisionText API](https://firebase.google.com/docs/reference/android/com/google/firebase/ml/vision/text/FirebaseVisionText) to locate how the position information can be retrieved from ML Kit.


# Annotating facial contours

The facial recognition library within ML Kit provides a lot of detail about faces that have been recognized. One of the things that it can report is facial contours, like the outlines of eyes, lips, etc.

Using the [FirebaseVisionFace API](https://firebase.google.com/docs/reference/android/com/google/firebase/ml/vision/face/FirebaseVisionFace) and the [FirebaseVisionFaceContour API](https://firebase.google.com/docs/reference/android/com/google/firebase/ml/vision/face/FirebaseVisionFaceContour) extract some of the facial contours and annotate the image with them. You can use the provided `drawLine` function to assist you with this process. Feel free to experiment with different colors as you see fit.

Would it be possible to use these contours to recognize if two images contained the same person? What else might these contours be used for? Discuss with your neighbors.
