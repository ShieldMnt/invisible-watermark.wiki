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

## Test Result
* Input Image: 1960x1080 Image
* Watermark: 64bits, string expression "qingquan"
* Encode Time: 350ms
* Decode Time: 150-200ms



