## Feature
Since Bandyer Android SDK v3.5.0 has been added the capability to use virtual backgrounds during a video call.

The virtual backgrounds available are the blurred background and the image background which has been uploaded via rest api.

To upload a virtual background image please refer to this [link](https://docs.bandyer.com/Bandyer-RESTAPI/#upload-company-background). 

Once the background has been uploaded it is required to update the company item with the new default background via update company REST api. 

To update a company via REST api please refer to this [link](https://docs.bandyer.com/Bandyer-RESTAPI/#upload-company-background).


## Usage

The virtual background extension is optional and can be imported adding the following dependency to your app's build.gradle file as well as the Kaleyra Video SDK.


#### Latest Virtual Background Extension version:

![Download](https://badgen.net/maven/v/metadata-url/maven.bandyer.com/releases/com/kaleyra/video-extension-virtual-background/maven-metadata.xml)

```groovy

implementation "kaleyra:video-extension-virtual-background:$extensionVirtualBackgroundVersion"


```