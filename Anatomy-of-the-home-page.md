The blog information needs to be at the top of the content above the `___`, with each item on a separate line.

```
title: Baloo's blog
bear_domain: baloo.bearblog.dev
custom_domain: baloothebear.com
favicon: 🐻
meta_description: Look for the bear necessities
meta_image: https://i.imgur.com/3jxqrKP.jpeg
lang: en
custom_meta_tag: <meta name='bear-id' content='baloo' />
___

Hello, I am Baloo the bear and I'm a minimalist. 
```

# title

The title will show at the top of the blog and in all blog references.

# bear_domain 
*optional (default: your username)*

This is the `.bearblog.dev` web address. For example <herman.bearblog.dev>

# custom_domain
*optional*

Adding a custom domain requires upgrading your blog. You'll need to set up your DNS records as described [here](https://github.com/HermanMartinus/bearblog/wiki/Custom-domains).

# favicon
*optional (default: 🐻)*

Add any emoji as a favicon. 

# meta_description
*optional (default: first 160 characters of content)*

This is the description of the blog that shows up in search engines or when links are shared in messenger apps or social media. If no meta description is set, it will default to the first 160 characters of the content of the homepage. 

# meta_image
*optional*

This is a link to an image that will display when the link to this blog is shared on social media or in messenger apps.

# lang
*optional (default: en)*

The [html lang attribute](https://www.w3schools.com/tags/ref_language_codes.asp) to specify the language of the blog.

# custom_meta_tag
*optional*

This tag can be used for validating domain ownership with third-party services (like email capture). The structure of a meta tag is strictly `<meta name='' property='' content='' />`

# content

Content is all the text below the `___`. This is written in Markdown and will be parsed to HTML when the page is rendered.