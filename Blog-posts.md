## Blog posts

The core of this theme is a **Blog**, but you can decide to not have this section if you want a personnal website for example. The last 5 months with articles will be displayed on the [homepage](https://github.com/fuegowolf/cocoa-eh-hugo-theme/wiki/Homepage), and all articles will be available in the `blog` section.

If you want to add a blog section and a post, just type :

````
$ hugo new blog/your-new-post.md
````

### Header

This is a example header for a blog article : 

```
+++
date = "2016-12-18"
tags = ["tag1", "tag2"]
title = "Example article"
description = "Example description"
meta_img = "./images/example.jpg"
hacker_news_id = "XXXXXXXX"
lobsters_id = "XXXXXX"
author = "Test author"
+++
```

The majority of this attribute are optionals, you only need `date` and `title`.

See [twitter cards](https://github.com/fuegowolf/cocoa-eh-hugo-theme/wiki/Twitter-cards) to understand the `meta_img` attribute and [social links](https://github.com/fuegowolf/cocoa-eh-hugo-theme/wiki/Social-Links) for more information about linking to content shared to Hacker News and Lobsters.