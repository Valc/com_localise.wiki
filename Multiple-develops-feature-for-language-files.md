## What does this mean?

This feature allow handle language files in develop for many projects and trunks, for core and non core extensions.

By "Develop" i mean that are the changes in language files after the last Joomla release and before the next one.

So, with this feature, when is enabled:

* Allow know the text changes, new strings or new files in develop.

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

After your copy is created, edit it to configure the stuffs for 'Core package details' tab. This means:

* Configure all the required fields with your package data.

* From right side and "Released" tab, choose all the files to include when "Download package" button is pressed.

![configure first package tab](https://lh3.googleusercontent.com/-bBgRFEVl-u8/VUTVvkcxnOI/AAAAAAAAAUE/gHTWqMnABXY/w598-h467-no/Localise%2B-%2BPackage.png)

Now is time to go at "Develop details" tab.

* Ensure that 'Allow develop' option is set to 'Yes'.

* All the other fields are ok by default, but is important read the "Help to configure it" info (click and accordion will display it) to apply customized changes or know how to get Github tokens.

* Press on "Save" button and if all is ok the program will start getting the files in develop from Github at same time that the other fields by tab are saved.

![configure develop details tab](https://lh3.googleusercontent.com/-Ihop26md6mI/VUTctAe_huI/AAAAAAAAAVw/rcOCfu6snFM/w979-h420-no/configure_develop_details.png)

Now comeback to "Core package details" tab

* From the right side, this time choose the "Develop" tab and now that you have the files in develop from Github you can choose from the list the files to include when the "Download develop package" button is pressed.

* The other tab called "Extra files" allow you to add files only present in "Releaded" list to the downloable package in develop (not always there are files to choose there, so few times can to be empty).

* After all this one is done you can click the "Save and close" button and we are ready to know the news in develop.

* Note than get updates from Github have required open and save this view.

* Also note that when "Allow develop" is set to "No", no files to select in "Develop" tab are displayed and no changes in develop on translations view are displayed.

![In develop files tab](https://lh6.googleusercontent.com/-G7wx6uV8im4/VUTfg3wZdWI/AAAAAAAAAXE/489dBvCEn5I/w979-h421-no/in_develop_files_tab.png)

Now going to Components >> Localise >> Translations you can found 2 tabs: one called "Released" and other called "In develop changes report".

If you are hurry for finish the translation of the last Joomla released is suggested choose the "Released" tab.

If you are hurry for start the translation of the last changes in develop is suggested choose the "In develop changes report" tab.

Starting by the "Released" tab you can found the same info and list of files to translate than in official version, and added by "all features" as new:

* The special strings cases amount for released language files.

* If the language file have develop.

* The amount of new strings and text changes in develop by language file when present, and how many of them have been revised.

![Released tab](https://lh5.googleusercontent.com/-kU3G9g2tBKM/VUTsTTQx1dI/AAAAAAAAAYE/WUU57iwV4V0/w979-h417-no/released_tab.png)

Starting by the "In develop changes report" tab:

* You only can found the info related with develop changes for the filtered files and for all your packages with "Allow Develop" configured as "Yes".

* A "Revise it" linking to the keys in develop edition of that file directly (Have required edition rights).

* Note that if you wanna know all the changes at same time for all the client files is good to set the filter for "Number of items by page" to "All" (default is 20), and revise each client.

![Reports tab](https://lh4.googleusercontent.com/-glqocKFn6KM/VUTr9uK8UPI/AAAAAAAAAY0/BLBua6uumMQ/w979-h410-no/in_develop_report_tab.png)

The stuff is that one and other tab in translations view, clicking the link, allow you to edit the language file and translate the required one in "Released" or "In develop" from "Strings" tab.

![Edit translation](https://lh3.googleusercontent.com/-me7hQTwbCk8/VUUCE4cN1eI/AAAAAAAAAZg/mGL_mYFvh5c/w947-h467-no/edit_translation.png)

After all translation task in develop is done file by file, you can comeback at "Package" edition and click on 'Download develop package' to get it.

And if you wanna get a package with the released one, simply click in "Download package".

The stuff is that the released pack allow you create "v2", "v3" etc from the released strings and without get the task in develop, and the develop package allow you to have ready a package with all changes done just before next Joomla release.

The feature is not finished at all (new files in develop are not handled yet) and a good amount of details can to be added, but the basic seems that is running.

Enjoy it!

