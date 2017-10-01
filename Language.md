## Changing the language
To change the language of the plugin, open the "config.yml" file in "plugins/Worlds". It should contain those lines:

```
# Language of the plugin messages
# Possible options are: en (English), de (German)
language: "en"
```

Change the value in quotes after "language:" into the language you want to use. For example, to set the plugin on German, it should look like this:

```
# Language of the plugin messages
# Possible options are: en (English), de (German)
language: "de"
```

## Creating a new language
You're always welcome to translate the plugin into languages which don't exist yet or correct translations which already exist.

First, you need to download the plugin sources and go into the folder "resources/languages". Then, copy the "en.yml" file and rename it to the [ISO 639-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) of the language you want to create.

After you translated it, feel free to create a PR to add your translation to the plugin.