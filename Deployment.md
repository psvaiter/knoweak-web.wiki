This page documents how the app can be deployed in different servers.
It was tested and is available in the following platforms.

| Cloud server | Domain name |
| --- | --- |
| [surge.sh](http://surge.sh/) | https://knoweak-web.surge.sh |
| [Now](https://zeit.co/now) | https://knoweak-web.now.sh |
| [Netlify](https://www.netlify.com/) | https://knoweak-web.netlify.com |

> The chosen domains are already in use and only allowed users (i.e. me) may publish to them.

## Before you begin

Before executing the instructions for any of the targets below, you'll need to build the app.
This will produce a `dist` folder with the artifacts to be deployed.

From the project root folder:
```
> npm run build
```

You'll also see some instructions related to rewriting URLs. This is required for Single Page Applications perform client-side routing. As said in [Angular official documentation](https://angular.io/guide/deployment#server-configuration), _"There is no single configuration that works for every server"_.

## Surge

Copy the `dist/index.html` to `dist/200.html` before publishing.
This will allow proper client-side routing.

From the project root folder:
```
> surge ./dist --domain https://knoweak-web.surge.sh
```

References:  
http://surge.sh/help/getting-started-with-surge  
http://surge.sh/help/adding-a-200-page-for-client-side-routing  
http://surge.sh/help/using-https-by-default

## Now

Copy the file `now.json` to the `dist` folder.
This will allow proper client-side routing (and also has other configurations).

From `dist` folder run:
```
> now
```

It will automatically read the `now.json` file and apply the defined settings.
The site will be available under a random generated URL. When everything is ok, 
just make the official URL point to the new one.

In order to do that, run the following command from the `dist` folder.
```
> now alias <last generated name> knoweak-web
```

There you go the new version in https://knoweak-web.now.sh without downtime.

References:  
https://zeit.co/docs/getting-started/deployment#static-deployment  
https://github.com/zeit/serve-handler#rewrites-array  
[Blog post: New Static Deployments](https://zeit.co/blog/new-static-deployments?utm_source=twitter&utm_medium=social&utm_campaign=blog_new_now_statics&utm_content=long_post)

## Netlify

Copy the file `_redirects` to the `dist` folder.
This will allow proper client-side routing. _(I could not make it work yet.)_

From the project root folder:
```
netlify deploy
```

References:  
https://www.netlify.com/docs/redirects/#history-pushstate-and-single-page-apps  
https://www.netlify.com/docs/redirects/#handling-hostnames-and-protocols-differently

## Apache

Create a .htaccess file with the following rules.
```
RewriteEngine On  
# If an existing asset or directory is requested go to it as it is
RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI} -f [OR]  
RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI} -d  
RewriteRule ^ - [L]

# If the requested resource doesn't exist, use index.html
RewriteRule ^ /index.html 
```
