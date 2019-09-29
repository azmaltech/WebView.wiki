  
extension UIViewController{

 @objc func addWebLink(url: String) {
        
        UIApplication.shared.openURL(URL(string: url)!)
        
    }

}



// using code

    let myUrl = "https://apps.apple.com/us/app/id1460802015"    //  learn-authentic-islam-easily/
        
       addWebLink(url: myUrl)