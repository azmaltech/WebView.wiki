  **First**

 if let ytLink = youTubeLinkArray[indexPath.row].link {

         print("ytLink \(ytLink)")
                //cell.youtubeLink = ytLink
                
                        let fullNameArr = ytLink.components(separatedBy: "=")
                
                        let name    = fullNameArr[0]
                        let surname = fullNameArr[1]
                
                        print("split string name \(name) --- surname \(surname)")
                
                
               if let youtubeURL = URL(string: "https://www.youtube.com/embed/\(surname)") {
                  cell.youTubeWebView.loadRequest( URLRequest(url: youtubeURL) )
               }
               
                
                
            } else {
}

**Second**
 @IBOutlet weak var wv: UIWebView!
    
    
    override func viewDidLoad() {
        super.viewDidLoad()

       loadYoutube(videoID: "oCm_lnoVf08")
   
    }

    
    func loadYoutube(videoID:String) {

        guard
            let youtubeURL = URL(string: "https://www.youtube.com/embed/\(videoID)")
            else { return }

        wv.loadRequest( URLRequest(url: youtubeURL) )
    }

**Third**
     let webView = UIWebView()    // Position your player frame here

        webView.translatesAutoresizingMaskIntoConstraints = false
        self.view.addSubview(webView)

        webView.widthAnchor.constraint(equalToConstant: self.view.frame.size.width).isActive = true
        webView.heightAnchor.constraint(equalToConstant: self.view.frame.size.width/2).isActive = true
        webView.centerYAnchor.constraint(equalTo: self.view.centerYAnchor, constant: 0).isActive = true

        self.view.bringSubview(toFront: webView)

        // Playback options: play in-line and start playing immediately
        webView.allowsInlineMediaPlayback = true
        webView.mediaPlaybackRequiresUserAction = false

        // Set the id of the video you want to play
        let videoID = "swIoyaBUpEg" // https://www.youtube.com/watch?v=zN-GGeNPQEg

        // Set up your player
        let embededHTML = "<html><body style='margin:0px;padding:0px;'><script type='text/javascript' src='http://www.youtube.com/iframe_api'></script><script type='text/javascript'>function onYouTubeIframeAPIReady(){ytplayer=new YT.Player('playerId',{events:{onReady:onPlayerReady}})}function onPlayerReady(a){a.target.playVideo();}</script><iframe id='playerId' type='text/html' width='\(self.view.frame.size.width)' height='\(self.view.frame.size.width/2)' src='http://www.youtube.com/embed/\(videoID)?enablejsapi=1&rel=0&playsinline=1&autoplay=1' frameborder='0'></body></html>"

        // Load the HTML into your UIWebView
        webView.loadHTMLString(embededHTML, baseURL: Bundle.main.bundleURL)

**Four**
    @IBOutlet weak var wv: UIWebView!
    
  override func viewDidLoad() {

        super.viewDidLoad()

     let url = URL(string: "http://www.youtube.com/watch?v=fDXWW5vX-64")
        let request = URLRequest(url: url!)
        wv.loadRequest(request)
 
    }
