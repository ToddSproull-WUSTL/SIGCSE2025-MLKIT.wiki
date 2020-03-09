iOS Workshop Instructions

* Before we get started, please make sure you have the following software installed 
    * Xcode 11.3 or later
    * CocoaPods
    * [Firebase Account](https://firebase.google.com/)

* Download the iOS Template Application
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
  pod 'Firebase/MLVision'
  pod 'Firebase/MLVisionTextModel'
  pod 'Firebase/MLVisionFaceModel'
  pod 'Firebase/MLVisionLabelModel'
``` 
* After saving the Podfile, run ```pod install```
* Add the initialization code specified in step four (you need to add the command  ```import Firebase``` and the command  ```FirebaseApp.configure()``` to your AppDelegate.swift file.
* Open the Workshop app by clicking on the MLKitWorkshop.xcworkspace.
* Import Firebase in the ViewController.swift file 



# ML Kit Exercise 1 - Text Recognition
 
The first example we will introduce is text recognition using ML Kit.

Declare an instance of the Vision object at the top of the ViewController class right below the spinner object.

```
    private lazy var vision = Vision.vision()
```

Find the empty method textRecognition and replace it with the code below and test out text recognition in the simulator.

```
     @IBAction func textRecognition(_ sender: Any) {

        //Start the spinner while begin the text recognition process
        theSpinner.startAnimating()
        
        let vision = Vision.vision()

        let options = VisionCloudTextRecognizerOptions()
        options.languageHints = ["en", "hi"]
        
        //   let textRecognizer = vision.cloudTextRecognizer(options: options)
        let textRecognizer = vision.onDeviceTextRecognizer()
        // Pass in the image for the text recognizer to work with
        let visionImage = VisionImage(image: theImage.image!)
        
        textRecognizer.process(visionImage) { result, error in
            guard error == nil, let result = result else {
                //If you did not find text, stop spinner return
                    self.theSpinner.stopAnimating()
                    return
            }
            
            //For each block of text found, output it to console and the app
            //Then stop the spinner
            for block in result.blocks {
                let blockText = block.text
                print(blockText)
                self.theLog.text += "\(blockText)" + "\n"
            }
                self.theSpinner.stopAnimating()
         }
     }
 
```   

# ML Kit Exercise 2 - Image Labeling

The next exercise will demonstrate how to use Image Labeling in ML Kit.

Find the method named imageLabeler and replace it with the code below.

```
     @IBAction func imageLabeler(_ sender: Any) {
        theSpinner.startAnimating()
        let labeler = Vision.vision().onDeviceImageLabeler()
         let image = VisionImage(image: theImage.image!)

            labeler.process(image) { labels, error in
                guard error == nil, let labels = labels else { return }

                print("found images to label")
                // Task succeeded.
                // ...
                for label in labels {
                    let labelText = label.text
                    let confidence = label.confidence!
                    
                    print("\(labelText), \(confidence)")
                    self.theLog.text += "\(labelText), \(confidence)" + "\n"
                    
                    self.theSpinner.stopAnimating()
                }
                
            }
     }
```

# ML Kit Exercise 3 - Face Recognition


 First, paste the faceDetectorOption and facedetector variables below near the top of the ViewController.swift file (at line 21).

```
//Example 3 - Configure Face Detection options
    private lazy var faceDetectorOption: VisionFaceDetectorOptions = {
       let option = VisionFaceDetectorOptions()
       option.contourMode = .all
       option.performanceMode = .accurate
       option.landmarkMode = .all
       option.classificationMode = .all
       return option
     }()
       
    private lazy var faceDetector = vision.faceDetector(options: faceDetectorOption)

 
```
Next, find the method named faceRecognition and replace it with the code below.

```
     @IBAction func faceRecognition(_ sender: Any) {
        theSpinner.startAnimating()
        let image = VisionImage(image: theImage.image!)
             
        faceDetector.process(image) { faces, error in
            guard error == nil, let faces = faces, !faces.isEmpty else {
                 print("no faces detected")
                 self.theLog.text += "No faces detected" + "\n"
                 self.theSpinner.stopAnimating()
                 return
            }

            print("found faces")
            
            //Create transform for image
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
                        self.drawPoint(point, in: .cyan, transform: transform)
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

