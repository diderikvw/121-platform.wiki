## Process for getting English text & audio translated to other languages
Date: 6 May 2020

## Tool to use
- Transifex: <https://www.transifex.com/redcrossnl/121-platform/>

## Process
1. English copy (written & audio) is created
   - Developers write English copy in JSON-file (`en.json`)
   - This is possibly based on copywriter-input, but moving that into JSON is left out of this process.
   - Developers also add necessary HTML-tags (new-lines or bullet-lists).  
     This is done manually; or if tools/processes are used, that is not documented here.
   - An English audio-recording is made per JSON-entry.  
     It is stored as .mp3 with the name exactly matching the JSON-entry (e.g. ‘account.change-password.mp3’)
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
6. Record audio of confirmed translations
   - Designated foreign language recorder (maybe same as translator, maybe other for ‘tone of voice’ reasons)
   - Records one mp3-file per entry and sends to developer-team
   - Developer-team stores each mp3 with proper name, relating exactly to JSON-entry (see step 1).
7. Developer reviews recorded translation for quality / background noise
   - Potentially asks recorder to repeat step 6 for some entries.
8. Developer includes audio-files into 121-platform
9. User-test with reviewer/tester by listening to all files in PA-App flow (for tone of voice & content)
   - Potentially repeat step 6, 7 and 8 where necessary.
10. If the initial WhatsApp-message is added/changed for a language (i.e: `program.notifications[languageCode].whatsappPayment`), this must be added to the _approved message templates_ in Twilio. See [WORKFLOWS](https://github.com/global-121/121-platform/blob/master/services/121-service/WORKFLOWS.md#add-initial-whatsapp-message-to-twilio-approved-messages) for specific instructions. 


## Iteration
- The whole process starts again with a new batch of English content available (see ‘Triggers’)
- We can automate the integration of `en.json` in Transifex, but even so, we ‘inform translators of new content’ only every now and then, instead of it being a continual process.


## Additional one-time steps
- Invite translators/reviewers to Transifex-team
- Do short introduction / training session for translators (do during next actual translation round)
- Do short introduction / training session for reviewers (do during next actual translation round)


## Triggers 
When do we start a new round of translation:
- A new program is added (process needs to be created)
- A new language is added (process needs to be created))
- We or users notice that a text translation is missing in production during active program
- We or users notice that a voice translation is missing in production during active program
- We or users notice that a text translation is (or could be) wrong in production during active program
- We or users notice that a voice translation is (or could be) wrong in production during active program

For the following triggers, we don't start a new round at every item, but "every now and then". What this means exactly, will follow in practice. But parameters are (A) substantial batch: >~ 50 items; (B) frequency: max once per month; (C) upcoming release/program: when there is a specific deadline (A) and (B) will be irrelevant. 
- A new 'translation key' is created (new UI element that needs translation)
- an existing translation key is changed
- Someone notices that a voice translation is (potentially) wrong / missing in production, but NOT during active program
- Someone notices that a text translation is missing in the translation process
- Someone notices that a voice translation is missing in the translation process
- Someone notices that a text translation is wrong (or could be wrong) in the translation process
- Someone notices that a voice translation is wrong (or could be wrong) in the translation process

Special notice for the following case: an existing translation key is changed
- For written English, Transifex will solve this automatically. As the translation will disappear when the English value has changed even though the key is the same.
- But for audio this case is dangerous, as the code/interface will not notify us that something is wrong, because the key stays the same, and developers do not speak the foreign language, so do not notice it.
- So if developers change English content, this should be documented. For now this happens in: <https://github.com/global-121/121-platform/blame/master/interfaces/PA-App/src/assets/i18n/en.json>.

Nothing for this process needs to happen for:
- An existing translation key is removed
- A language is removed
- A program is removed/finished
