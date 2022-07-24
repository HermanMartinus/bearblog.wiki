Posts use a strict Markdown syntax, both for setting the post info such as title and link, as well as for writing the content. 

The header content needs to be contained between two `---` with each item on a separate line.

```
---
title: I like Bears
link: i-like-bears
canonical_url: https://example.com/i-like-bears
published_date: 2022-12-30
is_page: false
meta_description: Bears are pretty cool, according to science.
meta_image: https://i.imgur.com/3jxqrKP.jpeg
tags: bears, writing, thoughts
show_in_feed: true
---
```


# title

The title of the post. It will show at the top of the post and on the blog list (assuming [is_page](#is-page) isn't set to true).

# link 
*optional*

The **relative** link to the page. For example, if the link is set to `i-like-bears` this will show up at `https://subdomain.bearblog.dev/i-like-bears` or `https://customdomain.com/i-like-bears`.

This will be automatically generated from the title if not explicitly set. For example, a title of `This is a post` will automatically generate a link of `this-is-a-post`.

# canonical_url
*optional*

The canonical url is a meta element representing the "original" piece of writing in order for search engines to determine which one to index. If this post is the original the `canonical_url` can be left blank and will default to pointing to *this* post. If the post is a repost of content available elsewhere online, set the `canonical_url` to the url of the original post. 

## published_date
*optional - default: now*

The date at which the article is to be published. This can be left blank to post *now* or be set using the following standard: `YYYY-MM-DD`

If the `published_date` is set to a future date the the post will only show in the blog list or the discovery feed (assuming `show_in_feed` is `true`) on that date at midnight UTC. 

To select a time to post, this can be done by setting the date in this format: `YYYY-MM-DD HH:MM+TZ` (`2022-02-13 12:30+08:00` if the timezone is +8:00) or simply as `YYYY-MM-DD HH:MM` UTC.


## is_page
*optional - default: false*

This attribute specifies whether the post should function as a page. If set to `true` the post will not show up in the blog list, will not have the title set at the header, and will act for all intents and purposes as a page and not a blog post.

The page can be linked in the navigation bar of the blog using it's link. For example `[About me](/about-me/)` where the post (or page) has the `link` attribute set to `about-me`.

## meta_description
*optional - default: first 160 characters of content*

This is the description of the post that shows up in search engines or when links are shared in messenger apps or social media. If no meta description is set it will default to the first 160 characters of the content of the post. 

## meta_image
*optional*

This is a link to an image that will display when the link to this post is shared on social media or in messenger apps.

## tags
*optional*

A comma-separated list of tags which can be used for categorising the blog posts. This will auto-generate links in the blog list that can be used to filter posts. It can also be used to create custom blog list pages using the filtered lists. 

## make_discoverable
*optional - default: true*

This allows the post to be discovered in the [Bear Blog discovery feed](https://bearblog.dev/discover/). It is set to true by default.