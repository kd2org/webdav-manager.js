# WebDAV Manager, a lightweight JS WebDAV client

This is drop-in JS client that you can use to enhance the web interface of a WebDAV file server. Or you can use it on your computer to access any WebDAV server without installing anything.

![](scr_desktop.png)
![](scr_mobile.png)

* Fossil development repo: <https://fossil.kd2.org/webdav-manager/>
* Git mirror: <https://github.com/kd2org/webdav-manager.js>

## Features

* Localization support (currently: French, English)
* Responsive: works with mobiles and desktop browsers
* Support for light and dark theme
* Only 21KB gzipped! (JS+CSS)
* Single file, self-contained, no dependencies, no silly NPM stuff!

File management:

* Order files by name, date, or size
* Select and cut/copy/paste/move files between directories
* Delete selected files and directories
* Rename files and directories
* Download files individually
* Download selected files
* Download selected files as a ZIP archive
* Image thumbnails
* In-browser preview of images, text, videos, audio, MarkDown and PDF
* Viewing of office files (OnlyOffice, Collabora Online, EuroOffice)
* List and gallery display modes
* Display of used / available quota

File and directory creation:

* Create new directories
* Create and edit text files
* Upload files directly from browser
* Upload files using copy/paste
* Upload files with drag and drop
* Live preview of **MarkDown** files when editing
* Edition of office files (OnlyOffice, Collabora Online, EuroOffice)
* Optional integration of [Prism code editor](https://prism-code-editor.netlify.app) (+20 KB gzipped) for code/markdown editing

## Compatibility

This has been tested with the following servers:

* [KaraDAV](https://github.com/kd2org/karadav/)
* Apache 2.4 mod_dav
* NextCloud

## Demo

You can try the demo live at [https://kd2org.github.io/webdav-manager.js/demo.html](https://kd2org.github.io/webdav-manager.js/demo.html).

You can review the source code in this repo: the password is never stored, and only sent to the WebDAV server as part of basic auth.

This demo will only work with a WebDAV server that allows cross-origin requests (see section on CORS below).

## Usage

If your HTML page has a `data-webdav-url` attribute, the file manager will open up automatically using this URL when loading the javascript:

```
<html data-webdav-url="http://localhost:8080/dav/files/user/">
<body>
<script type="text/javascript" src="webdav.js"></script>
</body>
</html>
```

If you want to specify extra options, you can also just call the `WebDAVNavigator` function, the fist parameter being the WebDAV URL and the second being an object defining options.

```
WebDAVNavigator('http://localhost:8080/dav/', {'user': 'demo', 'password': 'abcd'});
```

### Options

* `user`: HTTP basic auth user name
* `password`: HTTP basic auth user password (not required if the HTML page is already in a password-protected directory)
* `wopi_host_url`: URL of the WOPI host to edit Office documents
* `wopi_discovery_url`: URL of the WOPI discovery XML, used to edit Office documents

## Install as the client for your WebDAV server

Just copy the `webdav.js`, `webdav.css` and `index.html` files to the root of your web server.

Edit the `index.html` file and change `data-webdav-url="/dav/"` to the actual web path of your WebDAV server. For example with ownCloud this might be `data-webdav-url="/owncloud/remote.php/webdav/"`.

### With Apache

Follow a [tutorial to setup WebDAV in your Apache](https://www.digitalocean.com/community/tutorials/how-to-configure-webdav-access-with-apache-on-ubuntu-18-04) and change the virtual host to something like that:

```
<VirtualHost *:80>
	ServerName webdav.localhost
	DocumentRoot /home/web/webdav-manager.js
	DAVLockDB /home/web/davlock.db

	# Actually store files in /home/web/data
	Alias /dav /home/web/data

	<Location />
		AuthType Basic
		AuthName "webdav"
		AuthUserFile /home/web/users.htpasswd
		Require valid-user
	</Location>
</VirtualHost>

<Directory /home/web/data>
	# Disable handlers
	<FilesMatch ".+\.*$">
		SetHandler !
	</FilesMatch>

	# Disable PHP
	<IfModule mod_php.c>
		php_flag engine off
	</IfModule>

	DAV On

	# Magic: use WebDAV manager for directory listings
	RewriteEngine On
	RewriteCond %{REQUEST_METHOD} GET
	RewriteRule .*\/$|^$ /
</Directory>
```

## Install as a local client

Just copy the `webdav.js`, `webdav.css` and `demo.html` pages to a directory on your computer, open `demo.html` with a web browser, then fill-in the server URL, user login and password, and you'll be connected :)

### CORS

For the client to work in this mode, your WebDAV server MUST set the following HTTP headers for `OPTIONS` requests:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
Access-Control-Allow-Headers: Authorization, *
Access-Control-Allow-Methods: GET,HEAD,PUT,DELETE,COPY,MOVE,PROPFIND,MKCOL,LOCK,UNLOCK
```

If your server doesn't set these headers, you won't be able to use this client, this is a security limitation of web browsers.

### NextCloud

As an example, here is the Apache configuration that will allow your local client to make requests to a NextCloud server:

```
<Location /remote.php>
	<Limit OPTIONS>
		Header always set Access-Control-Allow-Origin "*"
		Header always set Access-Control-Allow-Credentials "true"
		Header always set Access-Control-Allow-Headers "Authorization, *"
		Header always set Access-Control-Allow-Methods "GET,HEAD,PUT,DELETE,COPY,MOVE,PROPFIND,MKCOL,LOCK,UNLOCK"
		Header always set Allow "GET,HEAD,PUT,DELETE,COPY,MOVE,PROPFIND,MKCOL,LOCK,UNLOCK"
	</Limit>

	RewriteEngine On
	RewriteCond %{REQUEST_METHOD} OPTIONS
	RewriteRule ^(.*)$ $1 [R=200,L]
</Location>
```

## License

This software and its dependencies are available as anti-capitalist software under the GNU AGPL v3 license.

Text and data mining and AI training using contents of this software and dependencies are strictly forbidden, pursuant to Article 4(3) of Directive (EU) 2019/790. `<TDM-Reservation: 1>`

## Authors

* KD2.org / BohwaZ <https://bohwaz.net/> 2022-26
* Icons: Google Material Design icons

## Similar solutions

* [webdav-js](https://github.com/dom111/webdav-js)
* [WebDavFileTree](https://github.com/Kysic/webdavFileTree)
* [WebDAV Drive](https://github.com/club-1/webdav-drive)
