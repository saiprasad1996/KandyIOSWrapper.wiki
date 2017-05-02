## Setup 
This wiki page will show you how to setup your IOS project in Xcode with KandyIOS library along with dependencies.

## Steps 

1. Download [Alamofire](https://github.com/Alamofire/Alamofire) and [SwiftyJSON](https://github.com/SwiftyJSON/SwiftyJSON) from their respective repositories.
2. To install Alamofire follow the following steps
    * Extract the downloaded zip or tar ball
    * In the xcode project Navigation create a New group and name it Library(or any name you want)
    * Now drag "**Alamofire.xcodeproj**" and Source folder to the Library group in Xcode Project Navigation
    * Go to <your project>.xcodeproj file in the project navigation and click on "Build Phases" tab on the top. Click on "+" button under target dependencies and select Alamofire IOS.
    * Now click on "**Alamofire.xcodeproj**" and in the toolbar click on "App" Next to Stop button and select "Alamofire".
    * Then click on Run (play) button
    * Then get back to App by clicking on the "Alamofire" and select app name
3. To install [SwiftyJSON](https://github.com/SwiftyJSON/SwiftyJSON) follow the following steps
    * Extract the downloaded zip or tar ball
    * From the extracted folder drag "**SwiftyJSON.h**" and "**SwiftyJSON.swift**" to the project Navigation in Xcode.
4. Once the above dependencies are in place, you just have to copy "**KandyLib.swift**" from the project KandyIOSWrapper/KandyIOS/  to your project root directory.
5. That's it just call the function that's mentioned in the home page and start sending messages.