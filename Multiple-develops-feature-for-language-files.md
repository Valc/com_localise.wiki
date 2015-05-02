## What does this mean?

This feature allow handle language files in develop for many projects and trunks, for core and non core extensions.

By "Develop" i mean that are the changes in language files after the last Joomla release and before the next one.

So, with this feature, when is enabled:

* Allow know the text changes, new string or new files in develop.

* Allow translate the new in develop without overwrite the released strings.

* Allow download a develop package that is adding all your translation task in develop.

* Allow to do the same with more than one trunk or branch of the language files stored at Github (handle LTS and STS cases at same time, for example), always without mix the stuffs.

### How is this one working?
As is normal before try it you need:

* A fresh installation of the last Joomla release with com_localise (all features) installed.

* Configure the com_localise "Options" to your customized requirements.

* Your language pack installed (if you do not want to start from scratch).

* Verify from Components >> Localise >> Languages that your admin and site configuration is right there.

Now the steps are almost equal than always. Going to Components >> Localise >> Packages:

Duplicate the "Master core" to start your own xx-XX package.

![duplicate master core](https://lh5.googleusercontent.com/-c5fENgsXBoY/VUTNGsfZKeI/AAAAAAAAARY/KvoWbGPtDLY/w979-h369-no/duplicate_master_core.png)

After created your copy edit it to configure the stuffs:

![configure first package tab](https://plus.google.com/photos/117888802724098167679/albums/6144270800932510977/6144270804855135458?pid=6144270804855135458&oid=117888802724098167679)

Create your xx-XX language pack
This run going to Package edition and as extra configuring your xx-XX language pack, from the new tab
'Develop details' asign 'Allow dev' to 'Yes' and save to get the files in dev from the default selection (and next times edit and save to search updates at Github).

Now going to Translations you also can found a new tab called 'In dev report' where you can take a look in fast mode about new strings or text changes in develop, if present.

From the normal Translations view now you can to see for each file in translation if "Have dev", the "Extras in dev" and the "Text changes" amount, if present.

If present, editing the file as always now you can to found, within the 'Strings' tab another tab called 'In dev' where you can to found and translate the news in develop.

After all translation task in dev is done you can comeback at Package edition and choise the files in dev to include from the list and click on 'Download dev package' to get it.

The feature is not finished at all (new files in dev are not handled yet) and a good amount of details can to be added, but the basic seems that is running.

