First you must ensure that the `enable-web-hooks` setting in `config.yml` is set to `true`.

Then you need to create a `webhooks` directory in the same folder as the config (i.e. `config/ReforgedGTS/webhooks/`)

In this directory you will add the JSON files for each different type of WebHook.

There are three different types of event that have a related webhook:
* `publisher` - For when trades are created
* `purchaser` - For when trades are purchased
* `remover` - For when trades are removed

For each of these you'll need two files. One for the items and one for the Pokemon.

Which means if you had all enabled your file system would look like this:

```
config/
   ReforgedGTS/
       webhooks/
           publisher-pokemon.json
           publisher-item.json
           purchaser-pokemon.json
           purchaser-item.json
           remover-pokemon.json
           remover-item.json
       config.yml
       locale.yml
       guis.yml
```

Each JSON file contains the embed information.

Here is an example for the publisher-pokemon.json file:


