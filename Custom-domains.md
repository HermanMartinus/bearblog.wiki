You can add a custom domain to your blog. This is a 3 step process:
1. [Adding DNS records](#adding-dns-records)
2. [Validating your custom domain](#validating-your-custom-domain)
3. [Adding your custom domain to Bear](#adding-your-custom-domain-to-bear)
3. [Setting up HTTPS (optional)](#setting-up-https-on-your-custom-domain)
4. [Setting a 'www' subdomain (optional)](#setting-up-the-www-subdomain)

Note: We connect to your domains using **CNAME records** only.

## Adding DNS records

Once you have a domain registered with a domain registrar (preferably [Cloudflare](https://cloudflare.com)), add the following DNS record on in your DNS editor:

|Type|Name|Content|TTL|
|---|---|---|---|
|CNAME|{your domain}|shaped-krill-fusn49u0rpoovwvgh0i6za5w.herokudns.com|3600|

*(If you're having an issue setting a root CNAME record, here's [the solution](https://help.heroku.com/NH44MODG/my-root-domain-isn-t-working-what-s-wrong).)*

## Validating your custom domain

Go to your domain in your browser. It should show this page:
![Nothing here](https://i.imgur.com/KgqVXRm.png){width: 300px}

If this page is not showing, then there is an issue with your DNS record setup.

_Note that DNS records can sometimes take a few minutes to propagate. You can check your DNS record propagation with [DNS Checker](https://dnschecker.org)_

## Adding your custom domain to Bear

Back in the Bear dashboard, add the domain to the Custom Domain field. 

**Note: We don't currently provide SSL cetificates, so .dev and .app domains will only work if set up through a CDN like [Cloudflare](https://cloudflare.com) with proxy enabled and set to Flexible.**

## Setting up HTTPS on your custom domain

- Create a Cloudflare account at [Cloudflare.com](https://cloudflare.com).
- Move your domain name server to Cloudflare DNS server to the nameservers Cloudflare provides.
- Create a CNAME record as stated above.
- Go to tab SSL-TLS on the Cloudflare page and select your SSL/TLS encryption mode to `Flexible`.

![TLS Setup](https://i.imgur.com/qU70UZv.png)

## Setting up the www subdomain

If you would like to have a *www* subdomain (eg: https://www.example.com) add the following DNS record:
|Type|Name|Content|TTL|
|---|---|---|---|
|CNAME|www|shaped-krill-fusn49u0rpoovwvgh0i6za5w.herokudns.com|3600|

Then in your domain manager set up a page rule that forwards *@* (your root domain) to *www* (your subdomain).

This will redirect all traffic from https://example.com to https://www.example.com. Note that in this case the only CNAME record is the *www* subdomain.

