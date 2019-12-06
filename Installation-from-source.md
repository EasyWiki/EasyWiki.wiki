# Environment
1. Install the latest version of nodejs and npm.
[Nodejs download page](https://nodejs.org/en/download/)

2. Install pm2 and typescript
```
# npm install -g pm2 typescript
```

# Installing EasyWiki
1. Clone the repo
```
$ git clone https://github.com/WatcherWhale/EasyWiki.git
```

2. Install the modules
```
$ npm install
```

3. Run the build scripts to compile the typescript and sass files
```
$ npm run build
$ npm run build-css
```

# Configuring EasyWiki
You can find more info on the [configuration](https://github.com/WatcherWhale/EasyWiki/wiki/Configuration) page.

# Configuring pm2 ecosystem
To configure the pm2 ecosystem we need to open the file `ecosystem.config.js`.

You can find more info in the [pm2 documentation](https://pm2.keymetrics.io/docs/usage/application-declaration/)

The default config looks like this:
```js
module.exports = {
    apps : [
    {
        name: 'EasyWiki',
        script: 'app/app.js',
        autorestart: true,
        watch: ["config.json", "dev-config.json", "app"],
        max_memory_restart: '1G',
        env: {
            NODE_ENV: 'development',
            watch: ["dev-config.json", "app"],
            instances: 1
        },
        env_production: {
            NODE_ENV: 'production',
            watch: ["app"],
            instances: 4
        }
    }]
};
```

# Starting EasyWiki
To start the EasyWiki permanently run:
```
# npm start
or
# pm2 start app/app.js --env=production
```

To run EasyWiki with just node run:
```
# node app/app.js
```






