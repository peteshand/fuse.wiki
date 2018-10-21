## Texture API Proposal - Draft

### Texture from BitmapData
```
var bmd:BitmapData = Assets.getBitmapData("path/to/image.png");
var texture:ITexture = new BitmapTexture(bmd);
```

### Texture from URL
```
var texture:ITexture = new ImageTexture("url/to/image.png");
```

### Video Texture from URL
```
var texture:VideoTexture = new VideoTexture("url/to/video.mp4");
texture.play();
```