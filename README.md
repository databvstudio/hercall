<img src="assets/hercall_logo.png" alt="HerCall" width="240">

[Visit the HerCall portal](https://hercall.infoclick.app/)
---


HerCall helps women find support and information on protection from violence in the country they are in. It brings together emergency numbers, helplines, shelters, other support services, and links to legal resources. Visitors can look up a country directly or use the global coverage map to see which types of support are listed.

## How it works

- **Find support by country.** Select a country to see its listed emergency and support contacts. Call and WhatsApp buttons open the appropriate app where available. Contact cards include a source or service link when one is provided.
- **Find shelters and other support resources.** Expand the relevant sections to see shelters, referral services, and other resources for the selected country. Some shelters keep their addresses confidential for safety.
- **Look up local legislation.** The laws section lists legislation and protection measures, with links to official references where available.
- **Explore global coverage.** Use the interactive map to see where HerCall lists phone contacts, laws, shelters, or other resources. Select a marker to see the totals by category and the support information for that country.
- **Switch languages.** The interface is available in Brazilian Portuguese, English, and Spanish.
- **Suggest a resource or correction.** Use **Contribute more information** to share a new resource or suggest an update for review.

🔗 [Technical Architecture: For detailed BigQuery data modeling, table schemas, and data governance principles, check the Data Pipeline Documentation](./data/data_etl_pipeline.README.md)


## The MVP

The MVP was a mobile-friendly, multilingual directory with a country selector, expandable support and legal sections, and an interactive coverage map. Availability varies by country and category. The map shows resources listed in HerCall and may cover only part of the support available locally.

The portal reads a country-level data export. Python notebooks prepare the source records, BigQuery organizes the data, and the export supplies the records displayed in the portal. The interactive map uses Leaflet and OpenStreetMap.

---

![HerCall MVP layout on desktop and mobile](./assets/HerCall-Desktop-and-Mobile.png)

## Interface preview (Working) [Available here! ](https://hercall.infoclick.app/)

### Mobile and language options

![HerCall mobile interface in Brazilian Portuguese, English, and Spanish](./assets/home_multilanguage.png)

### Portal sections and their data sources

![HerCall sections and the BigQuery tables and views that support them](./assets/screens_all.png)

### Desktop

![HerCall desktop interface with the global coverage map and country support sections](./assets/portal_web_desktop.png)

## Run locally

From the repository root, start a local HTTP server so the browser can load the JSON directory.

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). Keep `index.html` at the root alongside the `assets/`, `databv_assets/`, and `data/` directories. The site uses HTML, CSS, and JavaScript and requires no build step.

## Configuration

| File or setting | Purpose |
| --- | --- |
| `data/hercall.json` | Published directory data by country, including contacts, shelters, other resources, and laws. |
| `assets/` and `databv_assets/` | Portal images and brand assets. |
| `index.html` | Entry point for the static site. |
| Cloudflare Pages | Hosts the static site from the repository root. |


## Video
[Watch the HerCall demo on YouTube](https://www.youtube.com/shorts/90CFzD_EasM)

<a href="https://www.youtube.com/shorts/90CFzD_EasM">
  <img src="https://i.ytimg.com/vi/90CFzD_EasM/hqdefault.jpg" alt="Play the HerCall demo on YouTube" width="100%">
</a>



[Project](https://projects.databvstudio.com/hercall)
## Credits

A DataBV project by Bia Vasconcelos.[Github](https://github.com/biavascobv)

<img src="databv_assets/logo.png" alt="DataBV" width="56">
