##Easy Export

### Preparation

* Install WPML to MLP by checking out this github repository. After that, change to the plugin directory and run
`$ composer install --prefer-dist --optimize-autoloader --no-dev`.


Export all content of every language is very easy. The export will create a single XML-File for every language and store it into `wp-content/uploads/wpml2mlp`. The export will only work in a single WordPress installation. Create the Multisite after the export of all languages.

Start an export.

1. Goto Tools -> Export. Here you see a tab-navigation Export / WPML Export. 
   switch to tab "WPML Export"
3. Here you see all your Languages. You can export a single language or performe a bulk export for all.
4. After the export files are created you can download the xml-file or click update, to run a new export.
5. That's it!


**Switch to Tools -> WPML Export**

![screen1](https://cloud.githubusercontent.com/assets/809219/21809750/517d4010-d749-11e6-8e36-5f33bed2188a.jpg)
![screen1 1](https://cloud.githubusercontent.com/assets/809219/21809749/5161083c-d749-11e6-9b98-3155a5d91b58.jpg)
![screen2](https://cloud.githubusercontent.com/assets/809219/21809751/518fb7ea-d749-11e6-8862-61775ef24391.jpg)


**Export your content**

![screen3](https://cloud.githubusercontent.com/assets/809219/21809752/5191d2e6-d749-11e6-86f4-c48bb2edac97.jpg)


**Be happy :)**

![screen4](https://cloud.githubusercontent.com/assets/809219/21809753/51954a20-d749-11e6-95d2-35100f1060df.jpg)

---
* **Next:** Import the content into MultilingualPress.
   * [Import via wpcli](https://github.com/inpsyde/wpml2mlp/wiki/Import-a-wpml-Export-into-a-MultilingualPress-Multisite#import-via-wpcli)
   * [Import via WordPress Importer](https://github.com/inpsyde/wpml2mlp/wiki/Import-a-wpml-Export-into-a-MultilingualPress-Multisite#import-via-wordpress-importer)

