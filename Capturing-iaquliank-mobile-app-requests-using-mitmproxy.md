The iaqualink API is unfortunately undocumented, which means the only way for third-party to build libraries/products on top of it is to reverse engineer it.

The best way to do so is by running a proxy to intercepts the requests made by the mobile application. One such proxy is called mitmproxy.

The process is fairly simple and shouldn't take longer than a few minutes, you just need a mobile device and the proxy running on the same network.

* [Install mitmproxy](https://docs.mitmproxy.org/stable/overview-installation/) and run it. You can use mitmproxy (command-line) or mitmweb (browser).
* Get the IP address of the machine running the proxy.
* Set your mobile device (e.g. for [iOS](https://blog.sayan.page/mitm-proxy-on-ios/)) to use the proxy (by default, the port will be 8080).
* Run the iaqualink application your mobile device, you should see some requests in mitmproxy. Success!

If you're reading this page, you've probably been told that your device wasn't supported and the first step was to document the API calls. Here's your chance to help!

Good luck!



