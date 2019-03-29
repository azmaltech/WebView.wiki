class WebViewOne:ViewController, WKNavigationDelegate{
    
    var webView: WKWebView!
    
  
    override func viewDidLoad() {
        super.viewDidLoad()
        
        let url = URL(string: "http://www.quranmazid.com/view/sura/1")!
        webView.load(URLRequest(url: url))
        webView.allowsBackForwardNavigationGestures = true
        
    }
    
    override func loadView() {
        
        webView = WKWebView()
        webView.navigationDelegate = self
        view = webView
        
    }
    
    
}
