# Config.json
## Style
### Title

This is the site title for your wiki.

### Logo & favicon

The logo will be displayed on the wiki itself while the favicon the icon is for in the browser tab.

### Theme
This is the default theme for the wiki, this should be the theme id (found in the theme files).

### maxAge
Is the maxage of the cookie for saving theme preferences.

## Web
### Port & httpPort
The http port is the redirect port to the https website.

The port is where the https website should run on.

### cookieSecret
Is the secret to secure cookies

### Ssl
This is an object that contains the relative paths to your ssl certificates.

### disableCache & cacheTTL
disableCache disables server caching.

The cacheTTL is the time (in seconds) the server cache should ive for.

### users
This is a collection with usernames and passwords to access the /refresh route.

### errorPages
This is an object to customize the error pages.

### cookieNotice
This is an object to customize the cookie notice.

### analytics
This is your google analytics id.

## Gitter
### repo
The url to the git repo to clone from

### timemout
The interval of time (miliseconds) the wiki should automaticaly refresh the git repo.

## Default config
```json
{
    "Style":
    {
        "title": "EasyWiki",
        "logo": "logo.png",
        "favicon": "favicon.png",
        "theme": "lux-light",
        "maxAge": 864000000
    },
    "Web":
    {
        "port": 443,
        "httpport": 80,
        "cookieSecret": "password",
        "ssl":
        {
            "key": "ssl/ssl.key",
            "cert": "ssl/ssl.crt"
        },
        "disableCache": false,
        "cacheTTL": 120,
        "users": {
            "easy": "wiki"
        },
        "errorPages":
        {
            "404": {
                "title": "Page not found",
                "description": "<i class=\"far fa-frown\"></i> Page not found!",
                "subtitle": "Whoops, this page doesn't exist.",
                "text": ""
            },
            "500": {
                "title": "Error",
                "description": "An error has occured!",
                "subtitle": "If this error keeps happening, contact an admin.",
                "text": ""
            }
        },
        "cookieNotice":
        {
            "title": "This website uses cookies",
            "message": "We use cookies to improve your experience. We use them to collect analytical data and to save your site preferences.",
            "accept": "Accept",
            "readmore": "Read More",
            "link": "/privacy"
        },
        "analytics": ""
    },
    "Gitter":
    {
        "repo": "https://github.com/WatcherWhale/EasyWiki-Testrepo.git",
        "timeout": 600000
    }
}
```