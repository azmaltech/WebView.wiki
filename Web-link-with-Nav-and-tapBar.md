import UIKit

class ViewController: UIViewController, UIWebViewDelegate {

    @IBOutlet weak var webView: UIWebView!
    override func viewDidLoad() {
        super.viewDidLoad()
        webView.delegate = self
        if let url = URL(string: "http://apple.com") {
            let request = URLRequest(url: url)
            webView.loadRequest(request)
        }
    }


func webView(_ webView: UIWebView, didFailLoadWithError error: Error) {
    print("webview did fail load with error: \(error)"

    let message: String = error.localizedDescription

    let alert = UIAlertController(title: "something", message: message, preferredStyle: .alert)
    alert.addAction(UIAlertAction(title: "Ok", style: .default) { action in
    // use action here
    })
    self.present(alert, animated: true)
}
}