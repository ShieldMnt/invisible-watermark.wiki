## Supported Algorithms:
* dwtDct: DWT + DCT
* dwtDctSvd: DWT + DCT + SVD

The method conducts embedding in frequency space with DWT + DCT transform. This method runs fast and can be used for tracking the upload user. At the same time, it is sensitive to image size change.

Below is the test result and method process of DWT + DCT method. As for DWT + DCT + SVD method, the test result is almost same with this method, but it runs slower due to svd decomposition.

## Test Result
This method shows it is not robust to size or aspect ratio change but robust to noise, color filter, brightness and jpg compress.
For better doc reading, we compress all images in this page, but the test is taken for 1920x1080 original image.

> * Input Image: 1960x1080 Image
> * Watermark: 64bits, string expression "qingquan"
> * Encode Time: 350ms
> * Decode Time: 150-200ms
> * Parameters: only take U frame to keep image quality, ```scale=36```

**Watermarked Image**

![wm](https://user-images.githubusercontent.com/1647036/106387712-03c17400-6416-11eb-9490-e5e860b025ad.png)

| Attacks | Image | Result |
| --- | --- | --- |
| JPG Compress | ![wm_jpg](https://user-images.githubusercontent.com/1647036/106387721-0e7c0900-6416-11eb-840c-8eab1cb9d748.jpg) | Pass |
| Noise | ![wm_noise](https://user-images.githubusercontent.com/1647036/106387874-c90c0b80-6416-11eb-99f3-1716f01f2211.png) | Pass |
| Brightness | ![wm_darken](https://user-images.githubusercontent.com/1647036/106387718-0cb24580-6416-11eb-83af-7f9e94f13cae.png) | Pass |
| Overlay | ![wm_overlay](https://user-images.githubusercontent.com/1647036/106387733-13d95380-6416-11eb-8aa4-b3d2acfa8637.png) | Pass |
| Mask | ![wm_mask_large](https://user-images.githubusercontent.com/1647036/106387726-10de6300-6416-11eb-99c3-4a0f70f99224.png) | Pass |
| crop 7x5 | ![wm_crop_7x5](https://user-images.githubusercontent.com/1647036/106387713-06bc6480-6416-11eb-8ae0-f64289642450.png) | Fail |
| Resize 50% | ![wm_resize_half](https://user-images.githubusercontent.com/1647036/106387735-15a31700-6416-11eb-8589-2ffa38df2a9a.png) | Fail |
| Rotate 30 degress | ![wm_rotate](https://user-images.githubusercontent.com/1647036/106387737-19369e00-6416-11eb-8417-05e53e11b77f.png) | Fail |


## Encode Process
### Input
```
 - BGR Image: bgr = matrix width x height x 3
 - watermark bits list: wm = [0,1,...]
 - watermark bits length: wmLen = 32
```

### Process
1. Convert BGR color space to YUV space
2. Take U frame, compute haar DWT transform. ```ca1, (h1,v1,d1) <- 2 dimension dwt(Uframe)```
3. split ```ca1``` into ```4x4``` blocks
4. For each block ```(b,n), b is 4x4 block, n means the n-th block```. compute DCT transform, ```coefficients = dct(b)```
5. Embed ```wmbit = wm[n % wmLen]``` into max non-trivial coefficient as below
```
(p,q) <- max(abs(coefficient[i][j]), i+j > 0)
if wmBit == 1 then: coef[p][q] = (coef[p][q]//scale + 0.75) * scale
else: coef[p][q] = (coef[p][q]//scale + 0.25) * scale
```
6. for each block, reverse DCT
7. reverse DWT
8. change YUV to BGR space

## Decode Process
### Input
```
 - BGR Image: bgr = matrix width x height x 3
 - watermark bits length: wmLen = 32
```

### Process
1. Convert BGR color space to YUV space
2. Take U frame, compute haar DWT transform. ```ca1, (h1,v1,d1) <- 2 dimension dwt(Uframe)```
3. split ```ca1``` into ```4x4``` blocks
4. For each block ```(b,n), b is 4x4 block, n means the n-th block```. compute DCT transform, ```coefficients = dct(b)```
5. Decode ```wmbit = wm[n % wmLen]``` from max non-trivial coefficient as below
```
(p,q) <- max(abs(coefficients[i][j]), i+j > 0)
if coef[p][q] % scale > 0.5 * scale then: wmbit = 1
else: wmbit = 0
```
6. calculate all watermark bits. Probably we decode the same bit from different blocks, we use avg > 0.5 to decide the final watermark bit

