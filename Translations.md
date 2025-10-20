_As of **August 2025**, Odoo no longer uses Transifex. Please do not submit any more translations to Transifex as these translations will not be used and instead use our [new translations platform](https://translate.odoo.com/)._

Translating Odoo
================

Within Odoo source code, all translatable terms (master terms) are written in international English (language code en_US). The administrator of an Odoo instance can load additional languages from the official translations.
As a result, the corresponding translations of all installed modules will be loaded in the database and used to replace the default English terms in the application interface for users changing their preferred language.

The easiest way to contribute to Odoo's translations is to use our dedicated [Weblate Translation platform](https://translate.odoo.com/). 

Translating with Weblate
--------------------------
Transifex provides a web-based translation interface, which can be used to translate. Its main features are:
* Web-based, accessible everywhere for anyone, and does not require any developer skill
* Offers a Translation Memory that automatically translates similar terms present in other versions and modules
* Provides collaborative reviewing features, and allows marking the terms that one thinks should be reviewed by other translators
* Automatically synchronized with the source code files (.pot) containing the translations, removing the need for manual updates


Translation teams on Weblate
------------------------------
By default, when you sign up in the platform, you will be assigned to the **User** team. This allows you to submit translation suggestions for any language currently available in the projects. To request access to directly change translations, email translations@odoo.com.

Every language is managed by a dedicated translation team.
Within each team, members can have different roles:
* **Translator**: can change translations
* **Reviewer**: can change translations and mark a translation as reviewed (i.e. verified that it is correct)
* **Coordinator**: can manage the members of the team and appoint Reviewers and Translators

If your language is not yet present in the project you would like to translate and you are motivated enough to manage the team, you can request the addition of this language at translations@odoo.com.
Do not request the addition of a localized version for the main country (e.g. no need for a `fr_FR` or `de_DE`) or localized version of a language  (e.g. `fr_BE`). We accept localized versions of a language but only to store the terms different than the master language (e.g. `fr`) and this should be submitted through a pull request on this repository.


How to determine where a term comes from when using Weblate?
-----------------------------------------------------------
For a better translation, it is often useful to know the context in which a term is used. While this part requires more technical knowledge of Odoo, it can be useful to check the "Source string location" of the term.

![transifex-occurence](https://cloud.githubusercontent.com/assets/564822/10880029/25b58cf0-8158-11e5-89d7-67908af4fdf4.png)

**Resource**: the module the term comes from, in above example, the "sale" module.

**Occurrence**: the reference (or list of references) where this term is used. Here is a few example of references used in Odoo 9.0:
  * model:ir.model.**fields**,field_description:purchase.field_purchase_order_date_order _the label of the field date_order from a purchase order_
  * model:ir.ui.**view**,arch_db:sale.view_order_form _the content of the view of the sale order_
  * model:ir.ui.**menu**,name:account.menu_finance_entries: _the name of the finance menu_
  * model:ir.**filters**,name:crm.filter_usa_lead: _the search filter for leads from USA_
  * model:ir.model.fields.**selection**,crm.selection__crm_lead2opportunity_partner__name__convert _one the possible value in a selection field of CRM_
  * **code**:addons/hr/models/hr **.py**:0: _a text inside the python code (e.g. an error message for the user). The path `addons/hr/models/hr.py:119` indicates the file of hr module_
  *  **code**:addons/project/static/src/js/project_form **.js**:0 _a text inside a javascript file (e.g. button labels, dynamic content).

But in the end, the best way is often to check on a Odoo instance directly. To do so, the easiest is probably to use the [Runbot](http://runbot.odoo.com/runbot), where you can test the different Odoo installations with all modules installed.


Can I use my own translation software?
--------------------------------------
Yes! But you will still need to upload your .po files within Weblate.


When will my translations appear in the software (or in GitHub)?
----------------------------------------------------------------

The translations are synchronized from Weblate to Github every few days. The availability of the translation depends of the way your Odoo instance is installed:
- Hosted on odoo.com: automatically done on Monday or Tuesday
- Source install: fetch the latest source from Github
- Packaged install: download the latest [nightly builds](https://nightly.odoo.com) on Monday

After updating the installation, an administrator has to reload the language in the menu **Settings > Languages > Add Language**.
![update-translation](https://user-images.githubusercontent.com/564822/176891259-c463cda1-e7f4-4649-9692-32b1dc423a7f.png)


Is it possible to modify source terms in Odoo?
----------------------------------------------
We prefer not to do it for stable Odoo versions at all. Changing the source terms (even a simple typo) would discard every existing translation for this term.
It is okay to [make a Pull Request](https://github.com/odoo/odoo/wiki/Contributing#making-pull-requests) on GitHub for changing source terms in the development version (`master`), however.

How to translate my chart of account into multiple languages?
-------------------------------------------------------------
A localization module (named `l10n_*`) contains the list of accounts, journals, taxes in a defined country. Most terms (journals, taxes names...) present into the localizations are typically translated in English (so developers who do not know the language can still understand it) and their corresponding official terms (i.e. in the country's language) are added in at development time to ensure correct term usage. These are considered special translations that are encoded within the code and are not available in Weblate.

Some countries  (e.g. Belgium or Switzerland) have multiple official languages and these objects can be translated in some defined languages (check `l10n_be` or `l10n_ch` for practical implementation detail). In this case it is acceptable to pick a language to be the source language (i.e. you can translate it into English or leave it as one of the country's official languages) and then add the other languages as translations.

To submit translations for localizations please use the following steps:

1. Find or create the translation inside the corresponding module.
  - If it is in a `.csv` or `.xml` file, then modify the file directly and go to step 3.
  - If it is in its localization `i18n` folder (e.g. the Dutch translations of `l10n_be` will be in `addons/l10n_be/i18n/nl.po`) either in a `.po` file or the `.pot` file, then go to step 2. If the corresponding language's po file is missing, then duplicate the corresponding `.pot` file to create the new translation.
2. Open the file using an external translation tool (e.g. [Poedit](https://poedit.net/)) and start translating
3. Once the translation done, [create a Pull Request](https://github.com/odoo/odoo/wiki/Contributing#making-pull-requests) to submit your translations

Translations License
--------------------
As was the case on Launchpad previously, Odoo translations are contributed and published under the Simplified BSD License. By contributing translations to the Odoo project you agree to publish them under the terms of the license. This does not affect your original copyright on the translations. The text of the license is as follows: 
```
Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

The views and conclusions contained in the software and documentation are those
of the authors and should not be interpreted as representing official policies,
either expressed or implied, of Odoo S.A.
```