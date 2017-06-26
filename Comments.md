## Available comment softwares

### Isso

[Isso](https://posativ.org/isso/) (also on [GitHub](https://github.com/posativ/isso)) is an opensource self-hosted comment software for your static blog. It's meant as a privacy-respecting replacement for Disqus.

To activate it you just need to specify an `issoHost` in your configuration file.

```
issoHost = "your-domain.org:1234"
```

To see how you can install and configure it, please review https://posativ.org/isso/docs/.

### Disqus

[Disqus](https://disqus.com) is an external comment system. It enables you to have comments on your static blog without the need to run additional software on your server.

To activate it you just need to specify a `disqusShortname` (@fixme?) in your configuration file.

```
disqusShortname = "XYW"
```

More information also in Hugo's documentation: http://gohugo.io/extras/comments/#disqus-support