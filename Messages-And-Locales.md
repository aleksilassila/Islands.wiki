# Locales

Islands supports user-defined locales or custom messages the same way EssentialsX plugin supports them. You can change the plugin language by editing `locale` field in config.yml. Currently the plugin supports locales `en` (English) and `zh_cn` (Simplified Chinese). If you have made a translation, consider supporting the plugin and submitting the locale to be available to everyone.

# Creating a custom locale

Locales can be used to customize the look of plugin messages or to translate the plugin. Islands uses java's Resource Bundles, and works much like Essentials' custom messages. The explanation below on how to create your own messages file is based on [Essentials' Wiki page on locales](https://wiki.mc-ess.net/wiki/Locale):

To create your own custom messages file / locale, copy a default message file for the locale you are using and place it in `plugins/Islands/`. You can find the latest messages files on [github](https://github.com/aleksilassila/Islands/tree/master/src), the messages files end with .properties. Do not rename the file: it has to be called `messages_<locale>.properties`. Do not delete any messages that you don't want to change: The plugin will look for all of the messages in your custom file, have you chosen to create one.

## Colours

If you decide to edit the locale files with a standard text editor, you may notice lots of text like '\u00a7'. These are Unicode character escapes, this is how you represent symbols and letters in ascii which do not exist in ascii. The most common of these you will see is '\u00a7' which represents the section symbol (§) which is used in Minecraft to make colour codes.

Most Java IDE's will do the conversion to and from Unicode automatically.

## Formatting messages

When you modify the messages, you may find formatting tags, such as {0} and {1}. The plugin replaces these tags with correct values, so make sure you don't accidentally delete them. If you want, you can reorder them though.

## Updating

For now, when the plugin finds a custom locales file, it will try to fetch all the messages from there (At least for now). When you update your plugin, make sure to also add new messages to your locales file. If a message is missing or has incorrect key, you will run into some errors.
