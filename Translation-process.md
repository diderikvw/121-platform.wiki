## Process for getting English text & audio translated to other languages
Date: 6 May 2020

## Tool to use
Transifex (https://www.transifex.com/redcrossnl/121-platform/) 

## Process
1. English copy (written & audio) is created
  a. Developers write English copy in JSON-file (en.json)
  - This is possibly based on copywriter-input, but moving that into JSON is left out of this process.
  - Developers also add necessary HTML-tags (new-lines or bullet-lists). This is done manually; or if tools/processes are used, that is not documented here.
  - An English audio-recording is made per JSON-entry. It is stored as .mp3 with the name exactly matching the JSON-entry (e.g. ‘account.change-password.mp3’)
2. Get English written text translated in Transifex
- Upload en.json in Transifex (manually: this could be automated, but updating it manually sometimes matches better with the translate-in-batches-cycle referred to under ‘Triggers’ later)
- Inform translators of new content
- NOTE: Context is very important. Translators should always be given some context, e.g. through screenshots of the flow, or through verbal explanation.
- Wait for translations to finish 
3. Get translated text reviewed in Transifex
- Inform reviewer (someone else than translator) of new content
- Reviewer possibly edits translations and then ‘marks as reviewed’
- Developer does quick review in Transifex, especially relating to special things like HTML-characters/variables. Developer fixes this himself.
o	If deemed necessary, developer gives feedback to translator/reviewer for next iteration
4.	Upload translated text in 121-platform
o	Export translations from Transifex and save as e.g. ny_MW.json (for Nyanja/Chichewa language in Malawi) or om_ET.json (for Oromo language in Ethiopia) in local code.
o	Developers run PA-app locally and check flow.
o	Push to Github (and thus to test-vm)
5.	Local language User test
o	Test with local language Tester (new person if possible, otherwise reviewer again)
o	Go through whole PA-app flow
o	Confirm written translation > potentially leads to changes into Transifex (step 3), and subsequently to a new upload in 121-platform (step 4)
6.	Record confirmed translation
o	Designated foreign language recorder (maybe same as translator, maybe other for ‘tone of voice’ reasons
o	Records one mp3-file per entry and sends to developer-team
o	Developer-team stores each mp3 with proper name, relating exactly to JSON-entry (see step 1).
7.	Developer reviews recorded translation for quality / background noise
o	Potentially asks recorder to repeat step 6 for some entries.
8.	Developer uploads audio into 121-platform
9.	User test with reviewer/tester by listening to all files in PA-app flow (for tone of voice & content)
o	Potentially repeat step 6, 7 and 8 where necessary.
 

Iteration
•	The whole process starts again with a new batch of English content available (see ‘Triggers’)
•	We can automate the integration of en.json in Transifex, but even so, we ‘inform translators of new content’ only every now and then, instead of it being a continual process.
 
Additional one-time steps
•	Invite translators+reviewers to Transifex
•	Do short introduction / training session translators (do during next actual translation round)
•	Do short introduction / training session reviewers (do during next actual translation round)

Triggers (when do we start a new round of translation) 
•	A new program is added (needs to be added)
•	A new language is added (needs to be added)
•	We or users notice that a text translation is missing in production during active program
•	We or users notice that a voice translation is missing in production during active program
•	We or users notice that a text translation is wrong (or could be wrong) in production during active program
•	We or users notice that a voice translation is wrong (or could be wrong) in production during active program
•	For the following triggers, we don't start a new round at every item, but "every now and then". What this means exactly, will follow in practice. But parameters are (A) substantial batch: >~ 50 items; (B) frequency: max once per month; (C) upcoming release/program: when there is a specific deadline (A) and (B) will be irrelevant. 
o	A new 'translation key' is created (new UI element that needs translation)
o	an existing translation key is changed
o	Someone notices that a voice translation is (potentially) wrong / missing in production, but NOT during active program
o	Someone notices that a text translation is missing in the translation process
o	Someone notices that a voice translation is missing in the translation process
o	Someone notices that a text translation is wrong (or could be wrong) in the translation process
o	Someone notices that a voice translation is wrong (or could be wrong) in the translation process
•	Special notice for the following case: an existing translation key is changed
o	For written English, Transifex will solve this automatically. As the translation will disappear when the English value has changed even though the key is the same.
o	But for audio this case is dangerous, as the code/interface will not notify us that something is wrong, because the key stays the same, and developers do not speak the foreign language, so do not note it.
o	So if developers change English content, this should be documented. For now this happens sufficiently well in https://github.com/global-121/121-platform/blame/master/interfaces/PA-App/src/assets/i18n/en.json.
•	Nothing for this process needs to happen for:
o	An existing translation key is removed
o	A language is removed
o	A program is removed/finished
