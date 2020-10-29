# Translation flow

## Creating translatable strings

1. Go to for example http://pa.micadoproject.eu/data_settings/user_types
2. Put a user type in 'translatable' and click on save. (NOTE it is important that all text fields are filled in, e.g 'user type' and 'description' otherwise the backend can't detect if it was translated or not. I will try to fix it later so that it also supports empty strings)
3. Go to http://pa.micadoproject.eu/data_settings/language
4. Click on 'SEND TO TRANSLATION PLATFORM', this will fetch translated strings from weblate and push new strings to weblate.


## Translating in weblate

1. Go to https://translate.micadoproject.eu/ 
2. Projects -> Micado Migrant app
3. Click on the component you want to translate and then choose the language.
4. Translate the strings and click on save.
5. Go back to the component and click on 'Commit' to push the translations to git.

## Fetching translations from weblate

1. Go to http://pa.micadoproject.eu/data_settings/language
2. Click on 'SEND TO TRANSLATION PLATFORM', this will fetch translated strings from weblate and push new strings to weblate.

