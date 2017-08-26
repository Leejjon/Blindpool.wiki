# Verifying the domain
This process is documented here:
https://cloud.google.com/appengine/docs/standard/java/using-custom-domains-and-ssl

But since I had a lot of problems with it, here are the steps I took.

* Go to the Google Cloud Console, to App Engine and click on settings.
![](http://i.imgur.com/JoPLo73.png)

* Add a custom domain. They ask you to pick your registrar, click on "Other" or "Anders" if you have your Google in Dutch like me.
![](http://i.imgur.com/WVYvOFX.png)

* Create the TXT record in your DNS zonefile (or the configuration page of your hosting company). Even though it said to have an empty name, my hosting company couldn't handle spaces or something so I had to use the @ value (which means a naked domain).
![](http://i.imgur.com/6HQBVR5.png)

Once the domain has been verified, Google will tell you to modify your DNS records like this:
![](http://i.imgur.com/96JQBEh.png)

I originally tried to make sure both naked domains and domains prefixed with www. worked so I added both a value for a naked domain (@) and a wildcard (*) for any other subdomain domain including www. 

![](http://i.imgur.com/zfcFSqR.png)
For some reason subdomains still don't work, but they don't really matter. Maybe I can remove the wildcards or rename them to www.

