# Image Comparison with Image Compression.
When someone made changes in the image in programs like Photoshop or Gimp and save image as a jpg file, s/he needs to choose the compression level (good quality and large file weight or visa Versa, from 0 to 100%). The compression algorithm makes some changes in pixels of the original image. When compression is near 60-70 quality lowering not much visible for human eyes tho, but still can be tangible for your algorithm even with a 10% sensitivity threshold.

So the question is will compression be a problem? 
Will high compression prevent your library work as expected?

Yes, image-comparison can help with it. Configuration `pixelToleranceLevel` can resolve this issue.

Above pdf file show tests with images with compression and how image-comparison handle it:
for big images 0.3 tolerance + 100-60%quality -> stable result

![test jpeg with compression (1)-01](https://user-images.githubusercontent.com/16310793/69868278-f2c92000-12b1-11ea-8a28-46e64b7408b4.jpg)
![test jpeg with compression (1)-02](https://user-images.githubusercontent.com/16310793/69868295-01173c00-12b2-11ea-9752-61f6315b15b0.jpg)
![test jpeg with compression (1)-03](https://user-images.githubusercontent.com/16310793/69868304-08d6e080-12b2-11ea-8c7e-17efc48bdc8c.jpg)
![test jpeg with compression (1)-04](https://user-images.githubusercontent.com/16310793/69868305-08d6e080-12b2-11ea-9acd-2bd5fcd10399.jpg)
![test jpeg with compression (1)-05](https://user-images.githubusercontent.com/16310793/69868307-096f7700-12b2-11ea-8fb9-c309ee2dfe7b.jpg)
![test jpeg with compression (1)-06](https://user-images.githubusercontent.com/16310793/69868308-096f7700-12b2-11ea-8007-9af735912320.jpg)
![test jpeg with compression (1)-07](https://user-images.githubusercontent.com/16310793/69868309-096f7700-12b2-11ea-9db9-8639aa031009.jpg)
![test jpeg with compression (1)-08](https://user-images.githubusercontent.com/16310793/69868310-0a080d80-12b2-11ea-8af4-15ffb35e766e.jpg)
![test jpeg with compression (1)-09](https://user-images.githubusercontent.com/16310793/69868312-0a080d80-12b2-11ea-8fc6-993161423b3f.jpg)
![test jpeg with compression (1)-10](https://user-images.githubusercontent.com/16310793/69868313-0a080d80-12b2-11ea-94c4-6afbef152c9b.jpg)
![test jpeg with compression (1)-11](https://user-images.githubusercontent.com/16310793/69868314-0a080d80-12b2-11ea-8ae6-86cc8b8a8480.jpg)

Thanks, [@Hexronimo](https://github.com/Hexronimo) for it! She provided an idea, test images and the results of the tests!