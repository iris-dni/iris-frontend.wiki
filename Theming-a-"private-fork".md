Create an empty [new private repository](https://github.com/new) on your Github account, select the "Private" option, then click Create.

On the following screen near the bottom, click "Import"
> <img alt="" src="https://cloud.githubusercontent.com/assets/547148/18585656/80543416-7c18-11e6-8ecf-017cd85923c1.png">

Paste `https://github.com/iris-dni/iris-frontend` into the field that says _Your old repository’s clone URL_, then click "Begin import".

Wait a few moments while the `iris-dni/iris-frontend` repo imports into your private fork.

Clone **your** repo to your local machine.
```
$ git clone https://github.com/yourname/private-repo.git
$ cd private-repo/
```

Install the project
```
$ npm install
```

## Theming

Duplicate the `./src/theme/` folder to a new folder for your custom theme to live.

Add the path to this folder to the `.env` file under the `THEME_PATH` variable, e.g

```
THEME_PATH=themes/mytheme
```

Edit the contents of your theme, including HTML includes for the header and footer (for webfonts, scripts).

Use the Sass files in `asset/styles` to over-write core colours and typography via maps.

You can also over-write any Javascript config for the project within the `config.js` file in your theme. For a list of all available settings, see the main `./src/settings/config.js` settings file.

Custom translation strings can be added via `translations.js` in your theme folder.

For all settings, a deep-merge is performed so only additions are required. Defaults will be used otherwise. 

## Updating

Fetch upstream changes to the IRIS software at any time by running:
```
$ npm run update-iris
```

A feature branch will be automatically created and pushed for you to create a pull request and review, before merging.
