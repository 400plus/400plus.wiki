# Introduction #

This guide should give some lights on how to translate `400plus` project to your language.

# Details #

With the Easter (2012) release it is now very easy to translate `400plus` to any language. (this includes the languages not supported by the camera).

First, you need to download the latest version of  [new_lang.ini](https://github.com/400plus/400plus/blob/master/languages/new_lang.ini) file. This is the base template (written in English) which you will translate.

Translating the file should be pretty straightforward, but you will have to obey one rule: _DO NOT USE MS-Windows's Notepad_. It does not support UTF-8 and will break the translation. Use UTF-8 capable editor as [Notepad++](http://notepad-plus-plus.org/) (it's free).

After you translate the file, save it as `LANGUAGGES.INI`, and put it on the CF card, replacing the original one (and use the latest [source release](https://github.com/400plus/400plus/releases/latest) if possible).

Test what you have done.

If you are satisfied, open a new [issue](https://github.com/400plus/400plus/issues) and put into the summary line something like: 'My Language translations'. _Do not forget to attach the file_.

That's all, Enjoy.