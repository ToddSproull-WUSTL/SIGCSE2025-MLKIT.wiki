iOS Workshop Instructions for [ML Kit](https://developers.google.com/ml-kit)

* Before we get started, please make sure you have the following software installed 
    * [Xcode 14.2](https://developer.apple.com/xcode/) or later
    * [CocoaPods 1.10](https://cocoapods.org/) or later 

* For people with Macs running the Apple silicon processor (such as the M1, M2) we need to run Xcode with Rosetta.
    * In your Applications folder, right-click on Xcode, select Get Info, and check "Open using Rosetta" under the General section 
* Clone the [iOS ML Kit Repo](https://github.com/ToddSproull-WUSTL/SIGCSE2023-MLKit-iOS.git "Instructions") in Xcode. (Select 'Clone' from the 'Source Control' menu)

* Run the application in Xcode to make sure the app loads properly in the Xcode Simulator (select the iPhone 12 Pro)
* Close Xcode
* Open up the terminal and navigate to the directory containing your Xcode project
* Run the command ```pod init```
* Open up the Podfile and paste in the code below the line # Pods for MLKitDemo
```
  pod 'GoogleMLKit/FaceDetection'
  pod 'GoogleMLKit/TextRecognition'
  pod 'GoogleMLKit/ImageLabeling'

end

post_install do |installer|
  installer.pods_project.targets.each do |target|
      target.build_configurations.each do |config|
      flutter_additional_ios_build_settings(target)
      xcconfig_path = config.base_configuration_reference.real_path
      xcconfig = File.read(xcconfig_path)
      xcconfig_mod = xcconfig.gsub(/DT_TOOLCHAIN_DIR/, "TOOLCHAIN_DIR")
      File.open(xcconfig_path, "w") { |file| file << xcconfig_mod }
      end
  end
end

``` 



* After saving the Podfile, run ```pod install```

* Open the ML Kit app by clicking on the MLKitWorkshop.xcworkspace.

* Add the code  ```import MLKit``` to your ViewController.swift file, right below the line ```import UIKit``` (line 9)

# ML Kit Exercise 1 - Text Recognition
 
The first example we will introduce is text recognition using ML Kit.


Find the method textRecognition, replace the contents of that method with the code below. Next, test out text recognition in the simulator.

```
        
        //Start the spinner while beginning the text recognition process
        theSpinner.startAnimating()

        let options: CommonTextRecognizerOptions = TextRecognizerOptions.init() 
        let textRecognizer = TextRecognizer.textRecognizer(options: options)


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

       } //end textRecognizer process
        


```   

# ML Kit Exercise 2 - Image Labeling

The next exercise will demonstrate how to use Image Labeling in ML Kit.

Find the method named imageLabeler and replace the contents of that function with the code below.

```
        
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
            }
            self.theSpinner.stopAnimating()
               if(labels.count < 1){
                     self.theLog.text += "No objects labeled" + "\n"
               }
        } //end imageLabeler process

```

# ML Kit Exercise 3 - Face Recognition

 This exercise demonstrates Face Recognition in ML Kit. Find the method named faceDetection and replace the contents of that function with the code below.

```        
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
           }  //end for face in faces

          //Done processing, stop the spinner
         self.theSpinner.stopAnimating()

       }  //end faceDetector process
           

```

Finally, we need to add a few helper functions to our project. Add the following methods right below the faceRecognition method.

```
   
    private func pointFrom(_ visionPoint: VisionPoint) -> CGPoint {
       return CGPoint(x: CGFloat(visionPoint.x), y: CGFloat(visionPoint.y))
     }

     
     private func drawPoint(_ point: VisionPoint, in color: UIColor, transform: CGAffineTransform) {
        let transformedPoint = pointFrom(point).applying(transform);
        UIUtilities.addCircle(atPoint: transformedPoint,
                              to: theImage,
                              color: color,
                              radius: Constants.smallDotRadius)
      }
```


We have added a utility function that allows you to place images over the detected face. To use it, place the method call below the UIUtilities.addRectangle call inside of the faceRecognition method. Pass into the method a string containing the name of the image to place on top of the detected face. Below is an example using the "smiley" image which is included in your project's assets. Also included is a mask image, see if you can place the mask on the person's face.  This will require some additional coding for the person to wear the mask properly. 

```
   UIUtilities.addImage(transformedRect, to: self.theImage, filename: "smiley")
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

ML Kit does more than just locate features, it can also report the location of them. It can be useful to annotate the images with information retrieved from ML Kit to see exactly what is going on. A UIUtitlies function `addRectangle` has been provided to you that can be used to add labeled boxes to the images. Try using them to do the following:

* Add rectangles around faces. The bounding box for faces has already been provided to you, so this should be straightforward.
* Add rectangle boxes around the pieces of text that were found. You'll have to use the [FirebaseVisionText API](https://firebase.google.com/docs/reference/android/com/google/firebase/ml/vision/text/FirebaseVisionText) to locate how the position information can be retrieved from ML Kit.  You will also need to apply a transform to map the coordinates of the text to the image on the screen.


# Annotating facial contours

The facial recognition library within ML Kit provides a lot of detail about faces that have been recognized. One of the things that it can report is facial contours, like the outlines of eyes, lips, etc.

Using the [Face API](https://developers.google.com/ml-kit/reference/swift/mlkitfacedetection/api/reference/Classes/Face) and the [FaceContour API](https://developers.google.com/ml-kit/reference/swift/mlkitfacedetection/api/reference/Classes/FaceContour) extract some of the facial contours and annotate the image with them. You can use the provided `drawLine` function to assist you with this process. Feel free to experiment with different colors as you see fit.

Would it be possible to use these contours to recognize if two images contained the same person? What else might these contours be used for? Discuss with your neighbors.

# Installing your app onto a device

Once you are finished modifying the code, you can install this app on your own device so that you can go show it off to all of your friends and colleagues. You will need to connect an iOS device to your computer and make sure Xcode recognizes it. Select your device from the dropdown menu used to pick the simulator.


# Using the camera

Code to interact with the camera has already been provided to you. The camera will only work with an iOS device, so make sure you have installed the app onto a device to test out this functionality.



