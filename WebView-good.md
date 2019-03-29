import Foundation
import UIKit

class WebViewCon: UIViewController, UIWebViewDelegate{
    
    let noInternetLabel = UILabel()
    var webView = UIWebView()
    
    var webUrl = ""
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        self.view.backgroundColor = .white
        
       // navigationItem.backBarButtonItem = UIBarButtonItem(title: "Back", style: .plain, target: nil, action: nil)

//        let rightBarBtnItem = UIBarButtonItem(title: "Refresh", style: .plain, target: self, action: #selector(rightBarBtnItemClick))
       
//        self.navigationItem.rightBarButtonItem = rightBarBtnItem
        
        
        let refreshBtn = UIBarButtonItem(barButtonSystemItem: .refresh, target: webView, action: #selector(webView.reload))
        
        navigationItem.rightBarButtonItem = refreshBtn
        
        self.webViewSetup()
        self.setupNoInternetLabel()
        
    }
    
    @objc func rightBarBtnItemClick(){
        
        webView.reload()
       
    }
    
    
    
    func setupNoInternetLabel(){
        
        noInternetLabel.frame =  CGRect(x: 0, y: 0, width: view.frame.size.width, height: view.frame.size.height)
        noInternetLabel.textAlignment = .center
       // noInternetLabel.text = "there are not internet"
        self.view.addSubview(noInternetLabel)
    }
    
    func webViewSetup() {
        
        
        
        webView.delegate = self
        webView.frame = CGRect(x: 0, y: 0, width: view.frame.size.width, height: view.frame.size.height)
       
        
        // let url = NSURL(string: "http://azmalonline.blogspot.com/")
        let myUrl = NSURL(string: webUrl)
        
        let myRequest = NSURLRequest(url: myUrl as! URL)
        webView.scalesPageToFit = true
        webView.loadRequest(myRequest as URLRequest)
        
        var scriptUrl = URL(string: webUrl)
        var data: Data? = nil
       
        if let scriptUrl = scriptUrl {
            
//            do {
//                let data = try Data(contentsOf: url)
//                // do something with data
//                // if the call fails, the catch block is executed
//            } catch {
//                print(error.localizedDescription)
//            }
            
           // data = Data(contentsOf: scriptUrl)
            
            do{
                data = try Data(contentsOf: scriptUrl)
                // do something with data
                // if the call fails, the catch block is ececuted
            } catch {
                print(error.localizedDescription)
            }
            
            
        }
        if data != nil {
          //  print("Device is connected to the Internet azmal")
            noInternetLabel.text = "the Device is PPPPPP"
        } else {
          //  print("Device is not connected to the Internet azmal")
            noInternetLabel.text = "Device is not connected to the Internet"
        }

        view.addSubview(webView)
        
    }
    
    // show indicator
    func webViewDidStartLoad(_ webView: UIWebView){
        ActivityIndicator.customActivityIndicatory(self.webView, startAnimate: true)
    }
    
     // hide indicator
    func webViewDidFinishLoad(_ webView: UIWebView){
        
        ActivityIndicator.customActivityIndicatory(self.webView, startAnimate: false)
    }
    
    // hide indicator

    func webView(_ webView: UIWebView, didFailLoadWithError error: Error){
        
        ActivityIndicator.customActivityIndicatory(self.webView, startAnimate: false)
    }
    
    
}
