In LerGO, translations are handled by using a JSON file (in the codebase, [lergo-ui/app/translations](https://github.com/lergo/lergo-ui/tree/develop/app/translations)). Each language has its own JSON file, e.g., en.json for English and he.json for Hebrew. You can take a look at one of the files to understand its structure.

## Reading translations by the code
When the code looks for a translation key (a phrase which needs to be translated, a static string in the HTML files), it tries to look for the key in the current language (selected by the user). If the key doesn't exist, it looks for it in general.JSON, and if the key doesn't exist there, it uses English as a fallback (and will output to the console an indication). As a last resort, you'll see *??? KEY ???*.

## Managing the translation process
In LerGO, we use [PhraseApp](https://phraseapp.com) to manage our translations.
Right now, PhraseApp and LerGO aren't integrated automatically, meaning the translations need to be manually synced between the codebase and PhraseApp. In the following steps described, it is assumed that you have a clone of our codebase, with the develop branch checked out, and that you're logged in the PhraseApp, with a user which have the appropriate permissions.

### Downloading translations from PhraseApp to the codebase:
__WARNING__: The steps completely override the translation file in the codebase, no smart syncing is implemented. In case of an error, revert to an older version of the file in git and try again.

1. Go to [LerGO's page in PhraseApp](https://phraseapp.com/projects/lergo/locales).
1. In the main view, find the language you want to handle.
1. Click its gray "Download" button.
1. A window will pop-up. In the "Format" select box, choose "Nested JSON (.json)".
1. Click "Download", save the file to the translation directory, sanity diff, commit (add new files if needed) and push.


