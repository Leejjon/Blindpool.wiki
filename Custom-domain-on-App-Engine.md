This process is documented here:
https://cloud.google.com/appengine/docs/standard/python/using-custom-domains-and-ssl

But since I had a lot of problems with it, here are the steps I took.

* Go to the Google Cloud Console, to App Engine and click on settings.
![](http://i.imgur.com/JoPLo73.png)

* Add a custom domain. They ask you to pick your registrar, click on "Other" or "Anders" if you have your Google in Dutch like me.
![](http://i.imgur.com/WVYvOFX.png)

* Create the TXT record in your DNS zonefile (or the configuration page of your hosting company). Even though it said to have an empty name, my hosting company couldn't handle spaces or something so I had to use the @ value (which means a naked domain).
![](http://i.imgur.com/6HQBVR5.png)



