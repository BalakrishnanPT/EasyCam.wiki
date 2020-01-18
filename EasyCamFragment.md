### EasyCam Fragment 
EasyCam Fragment contains all logic and configuration required for setting up a Camera View in your app. 

To implement a simple camera view in your app. Extend `EasyCamFragment` instead of Fragment. There are three abstract functions you need to override. 

1. getImageThumb() - You can get the thumbnail image of the captured image. The image is Low in size and quality. It is snap from texture view 
2. getImage() - You can get an Original image using this function. The Image is high in size and quality. It is from Camera Source
3. setTextureResource() - You should return the Texture Id in this callback 

#### How to trigger Image capture? 
You can trigger image capture using `takePicture()` function in EasyCamFragment. 

#### Customization
You can customize the following
1. Front and Back Camera selection 
2. Flash type
3. Full-Screen 
4. Manual Focus

[Here](https://github.com/BalakrishnanPT/EasyCam/blob/feature/EasyCamFragment/app/src/main/java/in/balakrishnan/cameramodule/easyCamFragmentExample/EasyCamFragmentExample.java) is an example 






