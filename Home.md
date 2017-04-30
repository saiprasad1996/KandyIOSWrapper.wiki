# Welcome to wiki page for KandyIOS Library
## Content
* **Brief Intro**
* **Dependencies**
* **Setting up**
* **Usage**
* **Library Reference**


### Brief Intro
This library is a Wrapper for Kandy REST API for IOS which can be used to send SMS with just calling a single function. The following are the dependencies which need to be setup before using the library.

### Dependencies
- [Alamofire](https://github.com/Alamofire/Alamofire)
- [SwiftyJSON](https://github.com/SwiftyJSON/SwiftyJSON)

### Setting up
For setting up please follow this page [Setup](https://github.com/saiprasad1996/KandyIOSWrapper/wiki/Setup)

### Usage
The library is a simple single swift file implementation using functional approach. All you need to do is to call the following function shown in the code.

```swift

func sendSMS(domain_api_key:String,domain_secret:String,user_id:String,source:String,destination:String,message:String) -> String

```
### Library Reference 
```
sendSMS(domain_api_key:String,domain_secret:String,user_id:String,source:String,destination:String,message:String)
```
This is the only function you need to call in your project code.
Refer the following table for function parameters used and its description.

| Parameter  | Description |
| ------------- | ------------- |
| domain_api_key  | Your API secret key  |
| domain_secret  | Your Domain Auth Token  |
| user_id  | Your user id for the domain  |
| source  | Your phone number |
| destination  | Phone number to which you want to send SMS |
| message  | Text message (preferrable utf-8 encoded)  |

**Note** : All of the above information can be retrived from Kandy Developer account Dashboard
