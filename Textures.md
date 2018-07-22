## Texture API Proposal - Draft

### Color Texture
```
var texture:ITexture = Texture.fromColor(0xFFFF99AA);
```

### Image Texture from BitmapData
```
var bmd:BitmapData = Assets.getBitmapData("path/to/image.png");
var texture:ITexture = Texture.fromBitmap(bmd);
```

### Image Texture from URL
```
var texture:ITexture = Texture.fromImageURL("url/to/image.png");
```

### Video Texture from URL
```
var texture:ITexture = Texture.fromVideoURL("url/to/video.mp4");
```

### Texture Atlas from URLs
```
var urls:Array<String> = ["url/to/image1.png", "url/to/image2.png"];
var texture:ITexture = Texture.fromImageURLs(urls);
```

### Texture Atlas from Textures
```
var textures:Array<ITexture> = [texture1, texture2, texture3];
var texture:ITexture = Texture.fromTextures(textures);
```
