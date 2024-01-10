## Process for getting English text translated to other languages
Date: 21 November 2023

## Tools to use
- Transifex: <https://www.transifex.com/redcrossnl/121-platform/>

## Translation process 

### PA App copy
1. English copy is created
   - Developers write English copy in JSON-file (`en.json`)
   - This is possibly based on copywriter-input, but moving that into JSON is left out of this process.
   - Developers also add necessary HTML-tags (new-lines or bullet-lists).  
     This is done manually; or if tools/processes are used, that is not documented here.
2. Get English written text translated in Transifex
   - Upload `en.json` in [Transifex > Resources > PA-App](https://www.transifex.com/redcrossnl/121-platform/pa-app/)  
     (Manually: this could be automated, but updating it manually sometimes matches better with the translate-in-batches-cycle referred to under ‘[Triggers](#triggers)’ later)
   - Inform translators of new content
   - **NOTE:** Context is very important. Translators should always be given some context, e.g. through screenshots of the flow, or through verbal explanation.
   - Wait for translations to finish 
3. Get translated text reviewed in Transifex
   - Inform reviewer (someone else than translator) of new content
   - Reviewer possibly edits translations and then ‘marks as reviewed’
   - Developer does quick review in Transifex, especially relating to special things like HTML-characters/variables. Developer fixes this themselves.
   - If deemed necessary, developer gives feedback to translator/reviewer for next iteration
4. Incorporate translated text into 121-platform code
   - Export translations from Transifex and save as e.g. `ny_MW.json` (for Nyanja/Chichewa language in Malawi) in local code.
   - Developers run PA-App locally and checks flow.
   - Commit+push to GitHub (and thus to test-environment)
5. Local language User test
   - Test with local language Tester (new person if possible, otherwise reviewer again)
   - Go through whole PA-App flow
   - Confirm written translation.  
     This potentially leads to changes into Transifex (step 3), and subsequently to new code in 121-platform (step 4)
6. If the initial WhatsApp-message is added/changed for a language (i.e: `program.notifications[languageCode].whatsappPayment`), this must be added to the _approved message templates_ in Twilio. See [WORKFLOWS](https://github.com/global-121/121-platform/blob/master/services/121-service/WORKFLOWS.md#add-initial-whatsapp-message-to-twilio-approved-messages) for specific instructions. 

### Seed-data copy
1. Extract the English copy to upload on Transifex from seed data:
   - For files other than message-template, use the [process-translation-files](https://github.com/global-121/121-platform/blob/master/services/121-service/seed-data/process-translation-files.js) script following the `Prepare file for transifex` instructions found in the file.
   - For message-template files, use the [process-message-template-files](https://github.com/global-121/121-platform/blob/master/services/121-service/seed-data/process-message-template-files.js) script following the `Prepare file for transifex` instructions found in the file.

2. Follow the same process as for the PA App copy

### 121 Portal copy
1. We do not use Transifex for this.
2. For now translations are being done by developers directly in the code, by using Google Translate, Copilot or something similar.
3. This can be re-evaluated in the future when exactly correct translations are important for a specific 121 implementation.


## When to execute this process

### Triggers 
When do we start a new round of translation:
- A new program is added (process needs to be created)
- A new language is added (process needs to be created)
- We or users notice that a text translation is missing in production during active program
- We or users notice that a text translation is (or could be) wrong in production during active program

For the following triggers, we don't start a new round at every item, but "every now and then". What this means exactly, will follow in practice. But parameters are (A) substantial batch: >~ 50 items; (B) frequency: max once per month; (C) upcoming release/program: when there is a specific deadline (A) and (B) will be irrelevant. 
- A new 'translation key' is created (new UI element that needs translation)
- an existing translation key is changed
- Someone notices that a text translation is missing in the translation process
- Someone notices that a text translation is wrong (or could be wrong) in the translation process

Special notice for the following case: an existing translation key is changed
- For written English, Transifex will solve this automatically. As the translation will disappear when the English value has changed even though the key is the same.
- So if developers change English content, this should be documented. For now this happens in: <https://github.com/global-121/121-platform/blame/master/interfaces/PA-App/src/assets/i18n/en.json>.

Nothing for this process needs to happen for:
- An existing translation key is removed
- A language is removed
- A program is removed/finished

### Additional one-time steps
- Invite translators/reviewers to Transifex-team
- Do short introduction / training session for translators (do during next actual translation round)
- Do short introduction / training session for reviewers (do during next actual translation round)
