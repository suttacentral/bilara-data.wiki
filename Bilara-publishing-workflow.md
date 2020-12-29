The following defines the process of making and publishing a translation on Bilara. 

- A translator is given read/write access to `bilara-data` repo.
- Their project is defined in `publication.json`.
- They log in to the webapp and make their translation.
- Their work is maintained in the `unpublished` branch of `bilara-data`
- Proof reading and so on is done.
- They click "Publish" on Bilara. This creates a PR.
- The PR is reviewed by the Publications Manager.
- The accepted text is shifted to the `published` branch and consumed by apps.
- Subsequent edits will require the translators to click "update" on Bilara.
- This will trigger a further PR. 
