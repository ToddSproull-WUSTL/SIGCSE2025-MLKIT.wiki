iOS Workshop Instructions

* Before we get started, please make sure you have the following software installed 
    * Xcode 11.3 or later
    * CocoaPods
    * [Firebase Account](https://firebase.google.com/)

* Download the iOS Template Application
* Run the application in Xcode to make sure the app loads properly in the Xcode Simulator
* Open up the [Firebase console](https://console.firebase.google.com/) and create a new project
    * Enter a project name and click continue
    * Leave "Enable Analytics" selected and click continue
    * Select a Google Analytics Account (or create a new one) and click Create Project
    * From the newly created project's page, under "Get started by adding Firebase to your app", select iOS
    * Enter an unique iOS Bundle ID (org.sigcse.mlkitworkshop) and click "Register App"
    * Download the GoogleService-info.plist file and click "Next"
    * Follow the instructions for running the pod commands from the terminal and click "Next"
    * Add the initialization code provided to the Workshop app in Xcode and click "Next"
    * Open the Workshop app by clicking on the MLKitWorkshop.xcworkspace (not the .xcdoeproj file) and launch the simulator again
    * In the Firebase console you should see your app communicating with the Firebase servers


# ML Kit Exercise 1 - Text Recognition
 
The first example we will introduce is text recognition using ML Kit.

Declare an instance of the Vision object at the top of the ViewController class right below the spinner object.

```
//Steps 1 and 2 - Text and Object Detection Vision instance
    private lazy var vision = Vision.vision()
```

Find the empty method textRecognition and replace it with the code below:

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

# ML Kit Exercise 2 - Object Detection

The next exercise will demonstrate how to use Object Detection in ML Kit.

Find the method named objectDetection and replace it with the code below.

```
     @IBAction func objectDetection(_ sender: Any) {
        theSpinner.startAnimating()
        let labeler = Vision.vision().onDeviceImageLabeler()
         let image = VisionImage(image: theImage.image!)

            labeler.process(image) { labels, error in
                guard error == nil, let labels = labels else { return }

                print("found stuff")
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


 