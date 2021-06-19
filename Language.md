Race files and the language.yml files include entries to completely customize the language of ChatBrawl (hexcolors are supported). To translate blocks/items/mobs in the plugin, you'll need to do some additional configuration. Follow the steps below!
1. Change the 'lang' setting in the language.yml file to your preferred minecraft language code, they can be found on:
   https://minecraft.gamepedia.com/Language

2. Put the correct LangUtils jar in your plugins folder and let it generate a folder
   Langutil version:
   * [LangUtils 1.14](https://ci.nyaacat.com/maven/com/meowj/LangUtils/2.2-SNAPSHOT/LangUtils-2.2-20191216.133812-7.jar)
   * [LangUtils 1.15](https://ci.nyaacat.com/maven/com/meowj/LangUtils/2.3-SNAPSHOT/LangUtils-2.3-20200613.105344-4.jar)
   * [LangUtils 1.16](http://www.mediafire.com/file/1fakhsu1z4ktgvu/LangUtils-mc1.16.1-2.4.1.jar/file)
   * [LangUtils 1.17](https://www.mediafire.com/file/n4d8trjx8vifk6s/LangUtils-mc1.17-2.5.x.jar/file)

3. In the generated LangUtils folder --> config.yml , make sure to add your desired language code under "LoadLanguage".

4. Restart to let it load/generate your language, now it should work!
