Few times is not easy know what file is really 100% translated or no due that file to translate maybe have text than means the same in our language, and the way to handle that one by main develop is using the 'Complete' check box by file or the 'Unchanged' state by key: good to have it, but 'Unchanged' means "maybe translated or maybe not translated" and that can create doubt between users translating language files.

We are talking about almost 300 language files, a lot of strings cases than maybe means the same in both languages and more than that special strings case.

## How many special cases are determined?
### Untranslatable strings
It is when the text to translate means the same in both languages or is using only untranslatable symbols or the text is a brand or mark.

Yes, maybe the user can force the use of a synonymous word, or change the symbol for a compatible text, or add a "TM" brand... but only to get that text as translated.

So, by default the text is untranslatable but the user can still edit it to use other alternative.

### Protected strings
It is when the text, translatable or not, should be protected against edition. Normally due is part of a help site URL and translate it can make crash the stuff, or maybe due is mandatory set to that key a fixed or sticky value.

So, by default the text should be protected against users edition.

### Keys to keep in target
It is when the our translation have required more strings than in reference language: translating samples title to install from installation language files, extra plural cases, customized CAPTCHA text, and similar cases that are called "Keys to keep as extra".

Note that these types are different from those that no longer exist between reference languages, also called "Keys to delete"

So, it is that keys not present in reference language that are required as extra in our translation.

## How to configure it?
I have started 2 variants than can help handling this type of special cases.

One is by check box close to each string when the file to translate is edited (allow check boxes for untranslatable string, protected strings and keys to keep in target).

The other one, that i have added and is used within "All features" pack where all this one is configured from the Com_clocalise "Options" tab.

![configure](https://lh5.googleusercontent.com/--6p1At8dtqk/VUStnSgn4WI/AAAAAAAAAP0/HMOOWGw-h94/w979-h411-no/configuring_special_cases.png)

After you have configured all your special strings or keys cases following the explained format by language tag, you can now go to "Translations" view and tab "Released" to verify that is running correctly:

![View](https://lh5.googleusercontent.com/bc22rdkOvc_DxBgw1UgPRrIoVcUcSTIRw3QuthR9kuQ=w978-h363-no)