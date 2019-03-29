//
//  WebViewTwo.swift
//  Ramadan
//
//  Created by Mohammad Azmal on 28/3/19.
//  Copyright © 2019 Mohammad Azmal. All rights reserved.
//

import Foundation

import WebKit

class WebViewTwo: UIViewController, WKNavigationDelegate {
    
var webView: WKWebView!

    override func loadView() {
        webView = WKWebView()
        webView.navigationDelegate = self
        view = webView
}


    override func viewDidLoad() {
        super.viewDidLoad()
        
        // 1
        let url = URL(string: "http://www.quranmazid.com/view/sura/1")!
        webView.load(URLRequest(url: url))
        
        // 2
        let refresh = UIBarButtonItem(barButtonSystemItem: .refresh, target: webView, action: #selector(webView.reload))
        navigationItem.rightBarButtonItem = refresh
        
}


    func webView(_ webView: WKWebView, didFinish navigation: WKNavigation!) {
        title = webView.title
}


}
