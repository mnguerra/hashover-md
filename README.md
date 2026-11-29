# HashOver-md

**HashOver-md** is a self-hosted PHP comment system. It adds a "comment section" to any website, by placing a few simple lines of JavaScript to the source code of any webpage.

HashOver-md allows completely anonymous comments to be posted, the only required information is the comment itself. It is intended as a replacement for services like Disqus or others.

HashOver-md is free and open source software, under the [GNU Affero General Public License](http://www.gnu.org/licenses/agpl.html), and it is based on Hashover by Jakob Barkdull (see [Original documentation and attribution](#original-documentation-and-attribution) section). 


Notable Features
---
<table>
	<tbody>
		<tr>
			<td>
				<ul>
					<li>Restricted use of HTML tags</li>
					<li>Display externally hosted images</li>
					<li>Five comment sorting methods</li>
					<li>Multiple languages</li>
					<li>Spam filtering</li>
					<li>IP address blocking</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>Notification emails</li>
					<li>Threaded replies</li>
					<li>Avatar icons</li>
					<li>Comment RSS feeds</li>
					<li>Comment layout templates</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>Automatic URL links</li>
					<li>Customizable HTML</li>
					<li>Customizable CSS</li>
					<li>Referrer checking</li>
					<li>Permalinks</li>
				</ul>
			</td>
		</tr>
	</tbody>
</table>


## Installation

### Prerequisites

First steps:

1. Download the last file from https://github.com/mnguerra/hashover-md/releases .
2. Extract the files under "hashover-md" at or upload them to your website's document root.
3. Give (chmod) all the files permissions "0644" (readable by all and writable by owner).
4. Give directories and PHP files permissions "0755" (readable by all, writable by owner, executable by all).
5. Give "hashover-md/pages" directory permission "0777" (readable, writable and executable by all).

> It is not recommended that permissions "0777" ever be used. For security reasons, the "hashover-md/pages" directory should be "given" (chown) to the user that the server is configured to execute PHP scripts as, for example "www-data". And then simply give the "hashover-md/pages" directory permissions "0755".**

### Required Setup

**The following actions are required before using HashOver.**

Create secrets.php and settings.php from secrets_initial.php and settings_initial.php and replace keys and mails for those created and used by you.

Edit the file `hashover-md/scripts/secrets.php` and make the following changes.
- Set a UNIQUE 8 to 32 character value for the `$encryption_key` variable.
- Set the `$notification_email` variable to any valid e-mail address.

**Optional Settings**

In the file `hashover-md/scripts/settings.php` settings for things such as language, default name, HTML design template, avatar icons, "Popular Comments", spam checking, default timezone, and more may be adjusted.

## Using HashOver-md

Once the files have successfully been downloaded, extracted, proper permissions set, and setup, all you need to do is copy the code to one of the two following implementation methods and paste it into your webpage(s):

```
<div id="hashover-md"></div>
<script type="text/javascript" src="/hashover-md/comments.php"></script>
<noscript>You must have JavaScript enabled to use the comments.</noscript>
```

**Optional**

The following JavaScript tag may be used with any or all of the following variables to disable specific input fields, by placing it before the `<script>` tag mentioned above:

```
<script type="text/javascript">
        var rows="4";        // Sets "Comments" field height
        var name_on="no";    // Disables "Name" field
        var email_on="no";   // Disables "E-mail" field
        var sites_on="no";   // Disables "Website" field
</script>
```

You may set the "count_link" query to display only a comment count linking to a specified page's comments. For example the following code will display "9 Comments (11 counting replies)".

```
<script src="/hashover-md/comments.php?count_link=http://example.com/%3Farticle=firefoxs-inspector-tool-as-3d-modeler-seriously">
</script>
```

Identify an HTML element as "cmtcount" `<span id="cmtcount"></span>` for example, and that element will display a comment count. This is useful in creating comment "widgets" / "buttons" that display the comment count and link to the comment section. The following code displays a link similar to the previous code:

```
<a href="#comments"><span id="cmtcount"></span> Comments</a>
```

Or load the comment's JavaScript asynchronously:

```
<div id="hashover-md"></div>
<script type="text/javascript">
(function() { 
    var s = document.createElement('script'), t = document.getElementsByTagName('script')[0];
    s.type = 'text/javascript';
    s.async = true; s.src = "/hashover-md/comments.php";
    t.parentNode.insertBefore(s, t);
})();
</script>
```


### Styling the Comments

To change how the comments look, use a [Cascading Style Sheet](http://en.wikipedia.org/wiki/Cascading_Style_Sheets)
(CSS) HashOver-md comes with a default style sheet named "comments.css" under the "hashover-md" directory.

Using the JavaScript method this style sheet is automatically placed in the page when the comments are displayed. This is not true for the PHP method. However, in both methods it is recommended that the following `<link>` element be placed in the `<head>` element of your website's webpage(s):

```
<link href="/hashover-md/comments.css" rel="stylesheet" type="text/css">
```

Alternatively, the following may be placed at the top of an existing style sheet:

```
@import url('/hashover-md/comments.css');
```

**Need more control over how the comments look?**

Editing the file `hashover-md/html-templates/default.html` allows you to move around the HTML elements of each comment, meaning you may change where each commenter's avatar icon and name appears, as well as where the date/permalinks, "Reply" and "Top of Thread" links appear.

However, rather than editing the `hashover-md/html-templates/default.html` file, it is recommended you edit a copy of that file, and then merely change the `$template` variable in the `hashover-md/scripts/settings.php` file. This way your changes won't be lost when you upgrade HashOver-md, and you will have a working fallback just in case.

**HTML in comments**

Users may post comments with a limited number of allowed HTML tags. These tags include `<b>`, `<u>`, `<i>`, `<s>`, `<pre>`, `<code>`, `<ul>`, `<ol>`, `<li>`, and `<blockquote>`. A user may also include an image in their posts using `[img]http://example.com/image.jpg[/img]`.

The hyperlink tag `<a>` is not allowed in comments, instead users can post URLs as-is and they will become links. This is done to help protect users against scams and SPAM, since links can't say something different than where they actually link to, thereby preventing phishing, for example.

### Use a canonical URL

A canonical URL uses the [canonical link element](http://en.wikipedia.org/wiki/Canonical_link_element) in the `<head>` section of a webpage to prevent the creation of multiple separate comment directories for multiple page URLs that present the same content. For example, `http://example.com/page.html` and `http://example.com/page.html?parameter=1` will have separate comment threads because the URLs are different, even if both URLs return the same content.

The following JavaScript will automatically use the URL in the canonical link element:

```
<script>
var canon_url = 
    (document.querySelector('link[rel="canonical"]') != null) ?
     '?canon_url=' + encodeURIComponent(document.querySelector('link[rel="canonical"]').getAttribute('href')) : '';
    document.write('<script src="/hashover-md/comments.php' + canon_url + '"><\/script>');
</script>
```

**Need more control than a canonical URL offers?**

If you need more fine tuned control over URL parsing, particularly what URL queries should be ignored, add unwanted URL queries, one per line, to a file named "ignore_queries.txt" under the "hashover-md" directory.

Adding a query name without a value will remove the query from comment directory names no matter what its value is. Adding a query name with a value (name=value) will only remove that specific query with that specific value from comment directory names. For example, add "lang" to the "ignore_queries.txt" file and the URLs `http://example.com/page.html?lang=en` and `http://example.com/page.html?lang=jp` will be treated as being the same page and thus display the same comment thread.

### Need to block an IP address?

If the `$ip_addrs` variable in the `hashover-md/scripts/settings.php` file is set to "yes", user IP addresses will be stored in their respective comment file(s). Those IP addresses can be used to block spamming, abusive, and/or obstructive users from posting and interacting with the comments all together. Simply add them, one per line, to a file named "blocklist.txt" in the "hashover-md" directory.

In addition to that, if the variable `$spam_IP_check` is set to 'php', 'javascript', or 'both' HashOver-md will check whether a visitor's IP address is in the database of spam server IP addresses maintained at [stopforumspam.com](http://stopforumspam.com/). If a visitor's IP address is in the database the visitor is most likely a spam server, and the script will exit with a message saying "<b>HashOver:</b> You are blocked!" while disallowing the visitor any interaction with the comments, and thus successfully preventing spam.

The value of `$spam_IP_check` determines in which mode(s) visitor IP address spam checking will be enabled. Generally, JavaScript mode is somewhat naturally protected against some forms of spam attacks, such as basic automated form filing, while PHP mode is not. If one is using PHP mode, they should also set `$spam_IP_check` to "php". Likewise, when using JavaScript mode `$spam_IP_check` should be set to "javascript", however, this isn't necessary if spam isn't an issue in JavaScript mode. Setting `$spam_IP_check` to "both" will enable spam checking in both modes, for those who make use of both modes.



## Original documentation and attribution

### Documentation

For the original HashOver documentation, please visit the original repository:
https://github.com/jacobwb/hashover


### Attribution

This project is a modified version of [HashOver](https://github.com/jacobwb/hashover),
created by **Jacob Barkdull** (github.com/jacobwb).


#### Main Changes from the Original

This project contains substantial modifications from HashOver 1.0.3rc4,
including:

- Custom HTML/CSS template adjustments
- Modifications to the spam filtering logic
- Configuration and localization tweaks
- Other adaptations for our environment
- Deleting of liking comments and rss feeds for comments


## License

This software is licensed under the **GNU Affero General Public License v3
(AGPL v3)**, as inherited from the original project.

- Copyright © Jacob Barkdull (original work)
- Copyright © Manel Guerra (css, viewing order and markdown format for comments)

See the [LICENSE](./LICENSE) file for the full text of the license.


