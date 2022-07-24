Posts use a strict Markdown syntax, both for setting the post info such as title and link, as well as for writing the content. 

The header content needs to be contained between two `---` with each item on a separate line.

# Available headers

## title

The title of the post. It will show at the top of the post and on the blog list (assuming `is_page` isn't set to true.

## link

*optional*

The **relative** link to the page. For example, if the link is set to `i-like-bears` this will show up at `https://subdomain.bearblog.dev/i-like-bears` or `https://customdomain.com/i-like-bears`.

This will be automatically generated from the title if not explicitly set. For example, a title of `This is a post` will automatically generate a link of `this-is-a-post`.

## canonical_url

The canonical url 