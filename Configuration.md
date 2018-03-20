## config.toml

If you don't know where to start, just use this `config.toml` file : 

```
baseurl = "https://example.com/"
theme = "cocoa-eh"
builddrafts = true
canonifyurls = true
contentdir = "content"
languageCode = "en-US"
layoutdir = "layouts"
publishdir = "public"
author = "Alexis Tacnet"
title = "Cocoa Enhanced"
disqusshortname = ""
pluralizelisttitles = false

[permalinks]
blog = "blog/:slug/"

[params]
dateform = "Jan 2, 2006"
dateformfull = "Mon Jan 2 2006 15:04:05 MST"
description = "Example blog"
copyright = "Copyright © 2015 Nishanth Shanmugham"
logofile = "img/logo.png"
faviconfile = "img/logo.png"
highlightjs = true
progressively = true
align_left = false
lang = "en"
github = "example"
email = "you@example.com"
linkedin = "john-example-aa80ue8è"
twitter = "example"
social_banner = "img/banner.png"
posts_navigation = true
small_banner_logo = false
```

And replace the fields by yours.

Note that if you already use cocoa but have updated to Hugo 0.18, you must lowercase every params of your existing `config.toml`. (like in the sample)

## Logo

The addition of a logo is one of the features that distinguishes cocoa-eh from the [original cocoa theme](https://github.com/nishanths/cocoa-hugo-theme). However, cocoa-eh can be used with or without a logo:
- To not use a logo, set the `logofile` parameter to `""`
- To use a logo, set the `logofile` parameter to the path to the logo file
Note that this parameter is set below the delimiter `[params]` in the above example file.