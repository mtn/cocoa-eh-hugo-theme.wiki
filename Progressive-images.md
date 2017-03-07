## Progressive images

You can activate the defering of images with this line in the `config.toml` : 

```
progressively = true
```

And call images in markdown like usual : 

```
![image](/images/image.jpg)
```

This will call the `/images/low/image.jpg` image and the `/images/image.jpg` that is supposed to be high res.