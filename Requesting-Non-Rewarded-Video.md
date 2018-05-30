#### Woobi Vidget with DMA support Non Rewarded Video
In WoobiVidget, It is possible to request non rewarded video ads.  

### General
`Woobi.init()` - to optimize the call to any API method, please call the init method in your app as soon as possible. This call carries the required operations for a clean and working state.  

Woobi Vidget Ad needs an ad instance to reveal its API. To create an ad instance use the following code:  
`WoobiVidgetAd mWoobiVidgetAd = Woobi.getWoobiVidgetAd(Activity activity, String appId);`  

Once a WoobiVidgetAd object were created and before calling get() / getAndShow(), activate the following:
`mWoobiVidgetAd.requestNonIncentVideo();` This is a setter and will not invoke an ad request.  

