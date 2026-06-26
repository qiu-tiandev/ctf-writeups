## Intuition
The challenge provided a stripped Windows system. Based on the challenge name and description ("Memory", "try to remember"), I suspected that the intended path involved Windows Recall.
## Walkthrough
1. I first checked the Windows Recall database directory at `C:\Users\J0hn\AppData\Local\CoreAIPlatform.00\UKP\{3EFAF4D8-7859-4A8D-9FCA-87FD43F97BAA}`, which contained several interesting files.
2. Inside the `ImageStore` directory, I found many files without extensions. Running `file` on them showed that they were actually image files.
![](image1.png)

3. To view them, I renamed the extensionless files to `.png` using the following script:

```bash
for f in *; do
  [ -f "$f" ] || continue
  mv -- "$f" "${f%.*}.png"
done
```
After renaming them, I could open the images normally.

4. One of the recovered images contained a MediaFire link:
https://www.mediafire.com/file/57otm9885g680gv

![](image2.png)

5. To get the author name, I queried the MediaFire API with the file's quick key:
https://www.mediafire.com/api/1.5/file/get_info.php?quick_key=57otm9885g680gv&response_format=json

The API response revealed the author name, which was base64-encoded.

![](image3.png)

6. Decoding the base64 value gave the flag content:
`5us_ai_f34tur3`

## Final flag
`sctf{5us_ai_f34tur3}`

## Acknowledgements
Credits to my teammate [CubeNotFound](https://github.com/CubeNotFound) for the initial solve.
