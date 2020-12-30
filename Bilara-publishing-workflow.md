The following defines the process of making and publishing a translation on Bilara. 

Step|Description|Who
-|-|-
1|The translator is given write access to the `bilara-data` GitHub repository. This allows the Bilara tranlsation app to communicate with GitHub's workflows, which maintain version control of texts and their publication to Suttacentral.|Suttacentral admin
2|The translator's project is defined in `publication.json`. This provides attribution for their translation on Suttacentral.|Publications helper
3|The translator logs into the [Bilara translation app](https://bilara.suttacentral.net/), navigates to their project (indicated by the bolded folder name) and begins translating.|Translator
4|Each time they select `UPDATE` in Bilara, an update is automatically pushed to the `unpublished` branch of the `bilara-data` repository.|Translator
5|(Optional) A translator can request peer review of their translation by *[method]* |Translator
6|(Optional) Peer reviewer/s can discuss or leave their comments via *[method]* |Peer reviewer/s
7|Once a translator is satisfied, they select `PUBLISH` in Bilara to complete the process.|Translator
8|This creates a *pull request*, which is reviewed and merged into the `published` branch of the `bilara-data` repository.|Publications helper
9|The translation is then published on [Suttacentral](https://suttacentral.net/) and can be utilised by other software/web apps - and people!|:tada::tada::tada: