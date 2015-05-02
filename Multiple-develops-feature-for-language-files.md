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

After created your copy edit it to configure the stuffs for 'Core package details' tab. This means:

* Configure all the required fields with your package data.

* From right side and tab "Released", choose all the files to include when "Download package" is pressed.

![configure first package tab](https://lh3.googleusercontent.com/-bBgRFEVl-u8/VUTVvkcxnOI/AAAAAAAAAUE/gHTWqMnABXY/w598-h467-no/Localise%2B-%2BPackage.png)

Now is time to go at the "Develop details" tab

* Ensure that 'Allow develop' option is set to 'Yes'.

* All the other fields are ok by default, but is important read the "Help to configure it" info (click and accordion will display it) to apply customized changes or know how to get Github tokens.

* Press on "Save" button and if all is ok the program will start to get the files in develop from Github at same time that the other fields by tab are saved.

![configure develop details tab](https://lh3.googleusercontent.com/-Ihop26md6mI/VUTctAe_huI/AAAAAAAAAVw/rcOCfu6snFM/w979-h420-no/configure_develop_details.png)

Now comeback to "Core package detais" tab

* From the right side, this time choose the "Develop" tab and now that you have the files in develop from Github you can choose from the list the files to include when the "Download develop package" button is pressed.

* The other tab called "Extra files" allow you to add files only present in "Releaded" list to the downloable package in develop (not always there are files to choise there, so few times can to be empty).

* After all this one is done you can click the "Save and close" button and we are ready to know the news in develop.

* Note than get updates from Github have required open and save this view.

* Also note that when "Allow develop" is set to "No" no files to select in "Develop" tab are displayed and no changes in develop on translations view are displayed.

![In develop files tab](https://lh6.googleusercontent.com/-G7wx6uV8im4/VUTfg3wZdWI/AAAAAAAAAXE/489dBvCEn5I/w979-h421-no/in_develop_files_tab.png)

Now going to Components >> Localise >> Translations you can found 2 tabs: one called "Released" and other called "In develop changes report".

If you are hurry for finish the translation of the last Joomla released is suggested choose the "Released" tab.

If you are hurry for start the translation of the last changes in develop is suggested chose by the "In develop changes report" tab.

Starting by the "Released" tab you can found the same info and list of files to translate than in main develop and added by "all features" as new:

* The special strings cases amount for released language files.

* If the language file have develop.

* The amount of new strings and text changes in develop by language file when present, and how many of them have been revised.

![Released tab](https://lh5.googleusercontent.com/-kU3G9g2tBKM/VUTsTTQx1dI/AAAAAAAAAYE/WUU57iwV4V0/w979-h417-no/released_tab.png)

Starting by the "In develop changes report" tab:

* You only can found the info related with develop changes for the filtered files and for all your packages with "Allow Develop" configured as "Yes".

* If the language file have develop.

* Note that if you wanna know all the changes at same time for all the client files is good to set the filter for "Number of items by page" to "All" (default is 20), for each client.

Translations you also can found a new tab called 'In dev report' where you can take a look in fast mode about new strings or text changes in develop, if present.

From the normal Translations view now you can to see for each file in translation if "Have dev", the "Extras in dev" and the "Text changes" amount, if present.

If present, editing the file as always now you can to found, within the 'Strings' tab another tab called 'In dev' where you can to found and translate the news in develop.

After all translation task in dev is done you can comeback at Package edition and choise the files in dev to include from the list and click on 'Download dev package' to get it.

The feature is not finished at all (new files in dev are not handled yet) and a good amount of details can to be added, but the basic seems that is running.

