
# HerCall - Portal Data Pipeline

HerCall is a multilingual portal that brings together support contacts, laws, and assistance resources organized by country. This document describes only the data pipeline that powers the **portal** [Visit the HerCall portal](https://hercall.infoclick.app/)

🔗 [Project Plataform Hercall](README.md)

---

![HerCall portal data pipeline](./hercall-data-pipeline-en.svg)

### **Data Analysis:** [HerCall — Violence Against Women (biavascobv)](https://github.com/biavascobv/Hercall_DataAnalysis_Violence-Against-Women)

 ---

## How data moves through the pipeline

1. **Collection:** public service directories (NO MORE and WAVE), the UN Women laws database, and suggestions submitted through the Help Us form.
2. **Preparation:** Python/Colab notebooks extract and normalize records; ISO country codes link each record to a country. Help Us submissions are reviewed before publication.
3. **Translation and organization:** supporting spreadsheets hold translations of service names and law titles, plus descriptions and operating hours when source text is available, in Portuguese, English, and Spanish.
4. **BigQuery:** separate tables store internal records, source data, and content prepared for publication.
5. **Export:** a script queries the public tables, builds `data/hercall.json`, and the static portal uses this file to display information by country and language.

Collection, review, and translation may still involve manual steps. The diagram shows the logical design of the MVP; the export and publishing automation must be validated before the full end-to-end pipeline can be considered operational.



## BigQuery tables

The tables are in project `databv-515802`, dataset `hercall`.

### Countries and navigation

| Table or view | MVP purpose |
| --- | --- |
| `dim_paises` | Country reference with ISO alpha-2/alpha-3 codes, names in Portuguese, English, and Spanish, and coordinates when available. |
| `vw_portal_countries` | Country list and metadata used by the portal selector, including the country-specific help link. |

### Contacts and laws

| Table | MVP purpose |
| --- | --- |
| `db_contacts` | Specialized contacts collected from the NO MORE directory: country, service name, channel, phone, category, website, and source reference. The exporter reads this table and uses translated service-name columns when available. |
| `db_portal_contacts_translated` | Documented output of the service-name translation step for `db_contacts`. This is an intermediate table; before export, translations must be available in the columns queried by the exporter in `db_contacts`. |
| `db_contact_country_links` | Official country support-page links identified in the NO MORE directory. |
| `db_laws` | UN Women laws and measures, combined with approved Help Us submissions. Each record has a stable identifier. |
| `db_portal_laws_translated` | Law titles in Portuguese, English, and Spanish, prepared for the portal. |

### Shelters and additional resources

| Table | MVP purpose |
| --- | --- |
| `db_portal_helpus_form` | Internal snapshot of form responses and review/moderation fields. It may contain personal data, such as submitter email, and must not be published or exported to the site. |
| `db_portal_helpus_resources` | Approved shelter resources and consolidated shelter records prepared for translation. Private submission and moderation fields are excluded from public content. |
| `db_portal_resources_translated` | Shelter resources prepared for the portal, with localized service names and translated descriptions/operating hours when source content is available. |
| `db_portal_helpus_additional_resources` | Additional resources collected from NO MORE and Help Us before translation. |
| `db_portal_helpus_additional_resources_translated` | Additional resources prepared for publication, with service names in Portuguese, English, and Spanish, and translated descriptions/operating hours when applicable. |

### File consumed by the site

| File | Purpose |
| --- | --- |
| `data/hercall.json` | Country-based export consumed by the static portal. It combines contacts, laws, shelters, and additional resources intended for public display. |

## MVP data sources

- [NO MORE Directory](https://nomoredirectory.org/) — international directory of support contacts and resources.
- [WAVE Network — Find Help](https://wave-network.org/find-help/) — directory of services and shelters.
- [UN Women — Global Database on Violence against Women](https://data.unwomen.org/global-database-on-violence-against-women) — reference for laws and measures.
- **Help Us** — project form for suggesting laws and resources; submissions are reviewed before publication.

## Data handling principles

- ISO country codes link records to countries and reduce issues caused by spelling variations.
- Community submissions are published only after review and approval.
- Personal data and internal moderation metadata stay in private tables and must not reach the public JSON file.
- Original text is preserved. Translations are stored in separate fields by language.
- Source information and reference links should travel with published records to support verification and updates.


![HerCall portal data pipeline](./screens_data.png)

