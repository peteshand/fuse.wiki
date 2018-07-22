`var texture:ITexture = Texture.fromColor(0xFFFF99AA);`

```
var bmd:BitmapData = Assets.getBitmapData("path/to/image.png");
var texture:ITexture = Texture.fromBitmap(bmd);
```

`var texture:ITexture = Texture.fromImage("url/to/image.png");`

`var texture:ITexture = Texture.fromImages(["url/to/image1.png", "url/to/image2.png"]);`

`var texture:ITexture = Texture.fromVideo("url/to/video.mp4");`

```
var textures:Array<ITexture> = [texture1, texture2, texture3];
var texture:ITexture = Texture.fromTextures(textures);
```
