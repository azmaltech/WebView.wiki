if iOS 9 or higher it's better to use SafariServices, so your user will not leave your app.

import SafariServices

  let url = URL(string: "http://azmaltech.com/about")
                let svc = SFSafariViewController(url: url!)
                present(svc, animated: true, completion: nil)


https://stackoverflow.com/questions/31628246/make-button-open-link-swift