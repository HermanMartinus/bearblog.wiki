*Note: As of 25 May 2022 these instructions are deprecated. Follow the instructions in your dashboard.*

## Adding DNS records

Once you have a domain registered with a domain registrar (preferably [Cloudflare](https://cloudflare.com)), add the following DNS record on in your DNS editor:

|Type|Name|Content|TTL|
|---|---|---|---|
|CNAME|**@**|shaped-krill-fusn49u0rpoovwvgh0i6za5w.herokudns.com|3600|

*If you want the blog on a subdomain (eg: https://blog.your-domain.com), substitute the **@** for **blog**.*

*If you're having an issue setting a root CNAME record [set a **www** subdomain instead](#setting-up-the-www-subdomain).)*

## Validating your custom domain

Go to your domain in your browser. It should show this page:

[[https://i.imgur.com/KgqVXRm.png|width=500px]]

*If this page is not showing, then there is an issue with your DNS record setup, revert to [step 1](#adding-dns-records).*

_Note that DNS records can sometimes take a few minutes to propagate. You can check your DNS record propagation with [DNS Checker](https://dnschecker.org)_

## Adding your custom domain to Bear

Back in the [Bear dashboard](https://bearblog.dev/dashboard/domain/), add the domain **(including the subdomain)** to the *Custom domain* field. 

*If you get the error "CNAME record for 'your-domain.com' has not been set correctly", revert to [step 2](#validating-your-custom-domain).*

## Setting up HTTPS on your custom domain

- Create a Cloudflare account at [Cloudflare.com](https://cloudflare.com).
- Move your domain name server to Cloudflare DNS server to the nameservers Cloudflare provides.
- Create a CNAME record as stated above.
- Go to tab SSL-TLS on the Cloudflare page and select your SSL/TLS encryption mode to `Flexible`.

[[https://i.imgur.com/qU70UZv.png|width=500px]]

## Setting up the www subdomain

For setting up a **www** subdomain (eg: https://www.your-domain.com), use the following DNS record instead:

|Type|Name|Content|TTL|
|---|---|---|---|
|CNAME|**www**|shaped-krill-fusn49u0rpoovwvgh0i6za5w.herokudns.com|3600|

Then in your domain manager set up a page rule that forwards **@** (your root domain) to **www** (your subdomain) to redirect all traffic from https://your-domain.com to https://www.your-domain.com.

*Note that there should only be one CNAME record.*

