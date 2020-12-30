The following defines the process of making and publishing a translation on Bilara. 

Step|Description|Who is responsible
-|-|-
1|The translator is given write access to the `bilara-data` GitHub repository. This allows the Bilara translation app to communicate with GitHub's workflows, which maintain version control of texts and their publication to SuttaCentral.|Publications manager
2|The translator's project is defined in `publication.json`. This provides attribution for their translations on SuttaCentral when they are published.|Publications manager
3|The translator logs into the [Bilara translation app](https://bilara.suttacentral.net/), navigates to their project (indicated by the bolded folder name) and begins translating.|Translator
4|When the translator enters any translation field, the translation is saved and automatically pushed to the `unpublished` branch of the `bilara-data` repository for safe keeping.|Translator
5|(Recommended) A translator can request peer review of their translation by *[method]* |Translator
6|(Recommended) Peer reviewer/s can discuss or leave their comments via *[method]* |Peer reviewer/s
7|Once a translator is satisfied with their final translation, they select `PUBLISH` in Bilara to trigger publication steps.|Translator
8|A *pull request* is created in the `bilara-data` repository, which is reviewed and merged into the `published` branch.|Publications manager
9|The translation is then published on [Suttacentral](https://suttacentral.net/) and can be utilised by other software/web apps - and people!|:tada::tada::tada:
10|When the translator makes a revision to a published translation, an `UPDATE` button appears on Bilara. Update when ready, this will create another *pull request* for the Publications manager. | Translator