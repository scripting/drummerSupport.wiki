Manton Reece, the developer of [micro.blog](https://micro.blog/), [created a connection](https://www.manton.org/2021/10/18/drummer-and-microblog.html) between Drummer and micro.blog that allows you to use [Drummer](https://drummer.land/) to write for his site, as you would for an Old School blog. 

I was able to tune up his code a little bit to make it run better in Drummer, so I thought I should share the code.

This is the code you can add to a command in the Scripts menu. To see how to do that, see the [Drummer scripting docs](http://docserver.scripting.com/drummer/scripting.opml#1627490175000). Note that you have to make minor mods to the code to make it work for your site, like replacing the name of my blog, with the name of yours. 

```
var urlOutline = opml.getHeaders ().urlPublic;
if (urlOutline === undefined) {
	dialog.alert ("Can't publish your outline because it doesn't have an \"urlPublic\" head-level attribute.");
	}
else { //ping the server
	http.readUrl ("https://micro.blog/ping?url=" + urlOutline); //ping the server
	http.readUrl ("http://micro.blog/ping?url=https://dave.micro.blog/feed.xml") //ask it to read the RSS feed
	
	var options = { //try to make the update happen immediately
		type: "POST",
		url: "http://micro.blog/ping", 
		data: "url=https://dave.micro.blog/feed.xml"
		};
	http.client (options, true); 
	
	speaker.beep ()
	}
```