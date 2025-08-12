# Source Code Context

Generated on: 2025-08-09T21:21:01Z

## Repository Overview
- Total Files: 19
- Total Size: 129448 bytes

## Directory Structure
```
.env
context/
  dir-home_abeselom_desktop_projects_freelance_freelancer_nenadask_poc_product_compare.md
  images/
input.csv
package.json
src/
  app.js
  output/
    results_1754774356418.csv
  routes/
    compare.js
  utils/
    attributeExtractor.js
    baseScraper.js
    batchProcessor.js
    competitorScraper.js
    csvGenerator.js
    csvReader.js
    gtinValidator.js
    imageComparator.js
    jsonLdParser.js
    productMatcher.js
    publicSheetReader.js
    serpFetcher.js

```

## File Contents


### File: .env

```
PORT=3000
SERP_API_KEY=b172ba38fd2e07d0e3f8d31ae5ed81b28feec6bd
USER_AGENT="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36"
ORGANIC_LIMIT=8
SHOPPING_LIMIT=4
USER_AGENT=Mozilla/5.0 (Windows NT 10.0; Win64; x64)
IMAGGA_KEY=acc_4535b0b8035247b 
IMAGGA_SECRET=6e59e202de85ef8e7343d438e5775557 

```





### File: context/dir-home_abeselom_desktop_projects_freelance_freelancer_nenadask_poc_product_compare.md

```markdown
# Source Code Context

Generated on: 2025-08-09T21:20:37Z

## Repository Overview
- Total Files: 19
- Total Size: 92013 bytes

## Directory Structure
```
.env
context/
  images/
input.csv
package.json
src/
  app.js
  context/
    dir-home_abeselom_desktop_projects_freelance_freelancer_nenadask_poc_product_compare_src.md
  output/
    results_1754774356418.csv
  routes/
    compare.js
  utils/
    attributeExtractor.js
    baseScraper.js
    batchProcessor.js
    competitorScraper.js
    csvGenerator.js
    csvReader.js
    gtinValidator.js
    imageComparator.js
    jsonLdParser.js
    productMatcher.js
    publicSheetReader.js
    serpFetcher.js

```

## File Contents


### File: .env

```
PORT=3000
SERP_API_KEY=b172ba38fd2e07d0e3f8d31ae5ed81b28feec6bd
USER_AGENT="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36"
ORGANIC_LIMIT=8
SHOPPING_LIMIT=4
USER_AGENT=Mozilla/5.0 (Windows NT 10.0; Win64; x64)
IMAGGA_KEY=acc_4535b0b8035247b 
IMAGGA_SECRET=6e59e202de85ef8e7343d438e5775557 

```





### File: input.csv

```

```





### File: package.json

```json
{
  "name": "product-compare",
  "version": "1.0.0",
  "main": "src/app.js",
  "scripts": {
    "start": "nodemon src/app.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "axios": "^1.11.0",
    "bottleneck": "^2.19.5",
    "cheerio": "^1.1.2",
    "csv-parser": "^3.2.0",
    "dotenv": "^17.2.1",
    "express": "^5.1.0",
    "hamming-distance": "^1.0.0",
    "image-hash": "^5.3.2",
    "imagga": "^0.1.2",
    "json2csv": "^6.0.0-alpha.2",
    "puppeteer": "^24.16.0",
    "serpapi": "^2.2.1",
    "string-similarity": "^4.0.4"
  }
}

```





### File: src/app.js

```javascript
require('dotenv').config();

const express = require('express');
const app = express();
const compareRoute = require('./routes/compare');

app.use(express.json());

app.use('/api', compareRoute);

// Error handling middleware
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({ error: 'Internal Server Error' });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});

```





### File: src/context/dir-home_abeselom_desktop_projects_freelance_freelancer_nenadask_poc_product_compare_src.md

```markdown
# Source Code Context

Generated on: 2025-08-08T10:18:38Z

## Repository Overview
- Total Files: 18
- Total Size: 54800 bytes

## Directory Structure
```
app.js
context/
  images/
output/
  results_1754600299947.csv
  results_1754600487182.csv
  results_1754600793828.csv
  results_1754647660496.csv
routes/
  compare.js
utils/
  attributeExtractor.js
  baseScraper.js
  batchProcessor.js
  competitorScraper.js
  csvGenerator.js
  csvReader.js
  gtinValidator.js
  imageComparator.js
  jsonLdParser.js
  productMatcher.js
  publicSheetReader.js
  serpFetcher.js

```

## File Contents


### File: app.js

```javascript
require('dotenv').config();

const express = require('express');
const app = express();
const compareRoute = require('./routes/compare');

app.use(express.json());
app.use('/api', compareRoute);

// Error handling middleware
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({ error: 'Internal Server Error' });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});

```





### File: output/results_1754600299947.csv

```
"base_url","search_term","result_type","competitor_url","similarity_score","word_count","json_ld_found","brand","model","gtin","price"
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/1187707/McKesson-Brand-87-50SG","N/A",862,"Yes","McKesson","87-50SG","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/1187712/McKesson-Brand-87-330","N/A",760,"Yes","McKesson","87-330","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://www.wholesalepoint.com/products/mckesson-87-50sg-pk.html?srsltid=AfmBOoripy4q1qGTKwWX0zIb3PaTgjFIJxIRdnmDo0oQmxNsqRcWc7sY","N/A",268,"No","","","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/374492/Cardinal-31115796","N/A",744,"Yes","{""@type"":""Thing"",""name"":""""}","31115796","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/1187710/McKesson-Brand-87-320","N/A",758,"Yes","McKesson","87-320","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://guardianhelmets.com/shop/soft-special-needs-helmet-guardian/","N/A",1498,"Yes","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://guardianhelmets.com/seizure-helmet/","N/A",550,"Yes","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://lifesupply.ca/guardian-gh-3-04-seizure-epilepsy-autism-helmet-black-extra-large/?srsltid=AfmBOopWXircmNIWF6O2hj9lsZ3gfEQwnqEgwhACyOYLknkfVPvMK_Ye","N/A",646,"No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://www.rehabmart.com/product/guardian-playmaker-helmet-40673.html?srsltid=AfmBOopobBw2aTq-0jE6Qcbp48QCpRZKrbfedfsMDJv9m9mtZyJ5-8sF","N/A",1533,"Yes","Guardian Innovations","","","140.95"
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://mms.mckesson.com/product/887505/Ek-Industries-Inc-4499-GAL","N/A",671,"Yes","{""@type"":""Thing"",""name"":""""}","4499-GAL","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://eki-chem.com/product/4499","N/A",83,"No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://mms.mckesson.com/product/1123997/Ek-Industries-Inc-4499-1L","N/A",714,"Yes","{""@type"":""Thing"",""name"":""""}","4499-1L","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://glmedicalsupplies.com/eki-neutral-phosphate-buffered-formalin-histology-reagent-1-gallon-4499-gal/?srsltid=AfmBOortiMof6mTRyjeB6v1CsfLY_wkGPPqQ-xwJy9UN8DF4EsQhMrdG","N/A",275,"No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://heymedsupply.com/histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-20-liter-each-1-4499-20l-4499-20l/?srsltid=AfmBOopEiBZI5VzqQ4zAYgUQokGoo2lRQ8ikDE79hZX0zUef236r2Si_","N/A",421,"Yes","Ek Industries Inc","","","63.82"
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://b2b.dickies.com/Product/mens-industrial-color-block-short-sleeve-shirt","N/A",290,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.alluniformwear.com/men-39-s-industrial-color-block-short-45-sleeve-shirt/2727939/p","N/A",1,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.midwestworkwear.com/dickies-0024-mens-industrial-color-block-short-sleeve-shirt?srsltid=AfmBOoqkSHhmgP05Mcj1v48TmFy1NIJQENe62ridkQKsFw3-oDUwSv0-","N/A",710,"No","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://www.amazon.com/Nellcor-OxiMax-MAX-N-Neonatal-Sensor/dp/B009NTQN2I","N/A",2124,"No","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://www.vitalitymedical.com/oximax-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOorXqpXbfYfaiI-vMg6zdCyP40mpSNU_DMCxeFg_Q3JuSiP5vlF9","N/A",804,"Yes","Mallinckrodt","","",22.25
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://www.wholesalepoint.com/product/Medtronic-MAXN-EA.aspx?srsltid=AfmBOoqBdiY2IoKh9eLjYO_rRMsUy3vvptaX0ddO8NkIKef0ZdDwqWr0","N/A",223,"No","","","",""
```





### File: output/results_1754600487182.csv

```
"base_url","search_term","result_type","competitor_url","similarity_score","word_count","json_ld_found","brand","model","gtin","price"
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/1187707/McKesson-Brand-87-50SG","N/A",862,"Yes","McKesson","87-50SG","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/1187712/McKesson-Brand-87-330","N/A",760,"Yes","McKesson","87-330","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/1187713/McKesson-Brand-87-2574","N/A",783,"Yes","McKesson","87-2574","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://www.wholesalepoint.com/products/mckesson-87-50sg-pk.html?srsltid=AfmBOoqPOQENy7UABvGDVMeWIoATJy32jkilo_NJtgUowIwTDJiS7HQA","N/A",268,"No","","","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://www.slimedical.com/ecg-monitoring-electrode-mckesson-foam-backing-non-radiolucent-snap-connector-50-per-pack-87-50sg.html?srsltid=AfmBOopv1eENP0u30Q79YoRCLSQx_Vy9OJOoKYA8RTEdpEBoyhE0eaUI","N/A",288,"Yes","McKesson","","","8.07"
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://lifesupply.ca/guardian-gh-4-seizure-epilepsy-autism-helmet-silver-oiys/?srsltid=AfmBOopNG7HY4cCDw0R43_yp1IhkaWChZkgaMVUP-FzUVOxoZB5Tsa4d","N/A",584,"No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://www.rehabmart.com/product/guardian-playmaker-helmet-40673.html?srsltid=AfmBOopGEYjDIHdtJvIVNS4qfaIV8oBem5L8GrHaxbzL91xmkVuH2Psh","N/A",1533,"Yes","Guardian Innovations","","","140.95"
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://mms.mckesson.com/product/887505/Ek-Industries-Inc-4499-GAL","N/A",671,"Yes","{""@type"":""Thing"",""name"":""""}","4499-GAL","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://eki-chem.com/product/4499","N/A",83,"No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://glmedicalsupplies.com/eki-neutral-phosphate-buffered-formalin-histology-reagent-1-gallon-4499-gal/?srsltid=AfmBOop9PubZSGYhxJx_mappgSFMrvVkcqJKZTImYvD9ErMB9DZlACH5","N/A",275,"No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://www.atcmedical.com/Exam-Room/Exam-Room-Supplies/887505/product.aspx?srsltid=AfmBOooGyxo1GAlQ-fwuQSX021yRYQkG4PraIPcfuGV2adqFcIGQJFKh","N/A",572,"No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://heymedsupply.com/histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-20-liter-each-1-4499-20l-4499-20l/?srsltid=AfmBOoq6J6luo6kf627CifZAqKIW7cC2gOCw1-SoGMkwH1sM5pPJxJZr","N/A",421,"Yes","Ek Industries Inc","","","63.82"
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://b2b.dickies.com/Product/mens-industrial-color-block-short-sleeve-shirt","N/A",290,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.alluniformwear.com/men-39-s-industrial-color-block-short-45-sleeve-shirt/2727939/p","N/A",1,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.zoro.com/dickies-mens-work-shirt-35-cotton-65-polyester-button-down-closure-blackred-24bker-rg-3xl/i/G9041724/","N/A",406,"Yes","Dickies","","","27.99"
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.zoro.com/dickies-mens-work-shirt-35-cotton-65-polyester-button-front-down-blackred-3xl-24bker-rg-3xl/i/G9041724/","N/A",406,"Yes","Dickies","","","27.99"
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.usaworkuniforms.com/products/dickies-s-s-industrial-color-block-shirt-24?srsltid=AfmBOopFSCPnXhCo-Bu_7IU5js6hFYRu4uKNaSFhp3MIbZfcH_UjIWqF","N/A",2826,"No","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://www.vitalitymedical.com/oximax-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOopkbhiS4Vag11fofVytNxGSHVIbw9_l6-CQCsmqUhutr3x2Wg7J","N/A",804,"Yes","Mallinckrodt","","",22.25
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://www.amazon.com/Nellcor-OxiMax-MAX-N-Neonatal-Sensor/dp/B009NTQN2I","N/A",2124,"No","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://honestmed.com/shop/Medical-Facility/Diagnostic-Instruments-Equipment/Oximeters/M114669?srsltid=AfmBOoo2FM4aCwiv7A7sEeNChtfk7DDy0IrvuOg-NSykIM47EhjACWaI","N/A",401,"Yes","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://www.blowoutmedical.com/oximax-max-n-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOopPpen_65yem12TxPAr06qJPU5THBycy-Lf_wq9FZsp8BCD2Fxy","N/A",336,"Yes","Mallinckrodt","","",697.71
```





### File: output/results_1754600793828.csv

```
"base_url","search_term","result_type","competitor_url","similarity_score","word_count","json_ld_found","brand","model","gtin","price"
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/1187707/McKesson-Brand-87-50SG","N/A",862,"Yes","McKesson","87-50SG","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/374492/Cardinal-31115796","N/A",744,"Yes","{""@type"":""Thing"",""name"":""""}","31115796","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://www.wholesalepoint.com/products/mckesson-87-50sg-pk.html?srsltid=AfmBOorQmDmWb_TzW9INUgksplLibmMQy1F7qJnEBV1COEQklm49t1qT","N/A",268,"No","","","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/1187710/McKesson-Brand-87-320","N/A",758,"Yes","McKesson","87-320","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - ","organic","https://mms.mckesson.com/product/1187713/McKesson-Brand-87-2574","N/A",783,"Yes","McKesson","87-2574","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://guardianhelmets.com/shop/soft-special-needs-helmet-guardian/","N/A",1498,"Yes","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://guardianhelmets.com/seizure-helmet/","N/A",550,"Yes","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://lifesupply.ca/guardian-gh-3-04-seizure-epilepsy-autism-helmet-black-extra-large/?srsltid=AfmBOop9G47p9JKY-l2FXQaOIrSH-MPM5qVJgNJXTW4k1JsNu52Rd5p6","N/A",646,"No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - ","organic","https://www.rehabmart.com/product/guardian-playmaker-helmet-40673.html?srsltid=AfmBOorx3aFbfxSL_GSqzRtr4vUmxC-6eYvLqeRCLQTS-_0_33okLhq9","N/A",1533,"Yes","Guardian Innovations","","","140.95"
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://mms.mckesson.com/product/887505/Ek-Industries-Inc-4499-GAL","N/A",671,"Yes","{""@type"":""Thing"",""name"":""""}","4499-GAL","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://eki-chem.com/product/4499","N/A",83,"No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://glmedicalsupplies.com/eki-neutral-phosphate-buffered-formalin-histology-reagent-1-gallon-4499-gal/?srsltid=AfmBOoqZbmLSFKCNY9sxfdGX9NeUg9NpBiEyaOgA4LH3VOF5p1XY2fN4","N/A",275,"No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://mms.mckesson.com/product/898066/EK-Industries-Inc-4499-10L?src=WR","N/A",692,"Yes","{""@type"":""Thing"",""name"":""""}","4499-10L","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - ","organic","https://heymedsupply.com/histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-20-liter-each-1-4499-20l-4499-20l/?srsltid=AfmBOoqEHYEXt4lIxdX9RrLzLzNe_uxxsaAI56ZM2Nkgyc9vNQGVNnqf","N/A",421,"Yes","Ek Industries Inc","","","63.82"
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://b2b.dickies.com/Product/mens-industrial-color-block-short-sleeve-shirt","N/A",290,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.alluniformwear.com/men-39-s-industrial-color-block-short-45-sleeve-shirt/2727939/p","N/A",1,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.zoro.com/dickies-mens-work-shirt-35-cotton-65-polyester-button-down-closure-blackred-24bker-rg-3xl/i/G9041724/","N/A",406,"Yes","Dickies","","","27.99"
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.zoro.com/dickies-mens-work-shirt-35-cotton-65-polyester-button-front-down-blackred-3xl-24bker-rg-3xl/i/G9041724/","N/A",406,"Yes","Dickies","","","27.99"
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - ","organic","https://www.usaworkuniforms.com/products/dickies-s-s-industrial-color-block-shirt-24?srsltid=AfmBOoqk8EIWfo2R3eNfQ4LdQ-fwyLiIhxG2ndkujdw8_pDVBeXL-K0r","N/A",2826,"No","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://www.vitalitymedical.com/oximax-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOoqntM9RuDJNabtnR9gG6art9I9AMjGWRN4c09mFsiPIcR9dtJdW","N/A",804,"Yes","Mallinckrodt","","",22.25
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://honestmed.com/shop/Medical-Facility/Diagnostic-Instruments-Equipment/Oximeters/M114669?srsltid=AfmBOooQoVIsEZ-YLRcodfNjce3cLFXOu6nkMvH03Cm2fk8BxuQquvEs","N/A",401,"Yes","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - ","organic","https://www.blowoutmedical.com/oximax-max-n-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOorIyg1bVX_RJNIs8NJXv4-fvLXH_Cu47zCarQxZP4IamUvxsaob","N/A",336,"Yes","Mallinckrodt","","",697.71
```





### File: output/results_1754647660496.csv

```
"base_url","search_term","result_type","competitor_url","similarity_score","word_count","json_ld_found","brand","model","gtin","price"
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://mms.mckesson.com/product/1187707/McKesson-Brand-87-50SG","N/A",862,"Yes","McKesson","87-50SG","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://mms.mckesson.com/catalog?node=31078795+26096129+32387901&query=1&id=MTIqVDZuSnp3cWZpMmcqemZvcGtPQWhaLVZRRjVSY1BjOVJvNEh4Y185aFFscWtLTWVEMmdOT0RmQSo%2A&sort=Po","N/A",834,"No","","","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://mms.mckesson.com/catalog?node=26638324","N/A",1187,"No","","","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://www.wholesalepoint.com/product/McKesson-87-50SG-PK.aspx?srsltid=AfmBOorIpvSM_dgGiF2k9t1L8oYG52zQxJt0CZV7-6vfcdByJYHNnqgI","N/A",268,"No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - Betty Mills","organic","https://pmc.ncbi.nlm.nih.gov/articles/PMC11220776/","N/A",5571,"No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - Betty Mills","organic","https://www.kcsdschools.net/post-details/~board/kcsd-news/post/guardian-caps","N/A",270,"No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - Betty Mills","organic","https://mbhsspartans.com/news/2024/10/30/mbhs-football-makes-history-with-guardian-caps.aspx","N/A",308,"Yes","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - Betty Mills","organic","https://pmc.ncbi.nlm.nih.gov/articles/PMC11511751/","N/A",6320,"No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - Betty Mills","organic","https://www.tiktok.com/@tyler.m.webb/video/7450242975285792043","N/A",1,"No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - Betty Mills","organic","https://www.youtube.com/watch?v=mNxDmF_nR7g","N/A",10,"No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - Betty Mills","organic","https://www.wfla.com/sports/what-are-the-soft-shell-helmet-guardian-caps-that-tua-tagovailoa-says-he-wont-wear/","N/A",1486,"Yes","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - Betty Mills","organic","https://www.avantorsciences.com/us/en/category/27703728/formalin","N/A",1,"No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - Betty Mills","organic","http://mit.edu/~ecprice/Public/freq/googlelist.counts","N/A",3000000,"No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - Betty Mills","organic","https://www.lingexp.uni-tuebingen.de/z2/Morphology/baroni.rows","N/A",293561,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://b2b.dickies.com/products/category/shirts","N/A",280,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://riteacademy.com/s-Men-039-s-Industrial-Color-Block-Short-Sleeve-Shirt-Dickies/616244","N/A",1,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.zoro.com/dickies-mens-work-shirt-35-cotton-65-polyester-button-down-blackred-l-24bker-rg-l/i/G9041697/","N/A",404,"Yes","Dickies","","","27.29"
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.viccouniforms.com/Dickies-LS524-Mens-Industrial-Color-Block-Shirt-Short-Sleeve.html","N/A",835,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.esafetysupplies.com/products/mens-industrial-color-block-short-sleeve-shirt?srsltid=AfmBOorroz8qXUMgOe9wncT_MHaZFTtGOwBgVnQwthQHA0fqe1TXyh1y","N/A",552,"Yes","Workwear Outfitters","","",36.22
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.alluniformwear.com/men-39-s-industrial-color-block-short-45-sleeve-shirt/2727937/p","N/A",1,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.dicksworkclothing.com/dickies-industrial-color-block-short-sleeve-shirt.html","N/A",708,"No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://b2b.dickies.mx/Product/mens-industrial-color-block-short-sleeve-shirt","N/A",282,"No","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://www.rehabmart.com/product/nellcor-oxisensor-ii-oxygen-transducer-29770.html?srsltid=AfmBOoqqVabfNpxEx_ZhF4UxUvHJiIQBShVUfypPt09AzhJ7IxA7gohq","N/A",549,"Yes","McKesson","","","40.38"
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://www.vitalitymedical.com/oximax-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOorPqlBt5QDcDQwwYH4Z6SKOioDuiO4eqe0o2_W56HiM0xOHdoZL","N/A",804,"Yes","Mallinckrodt","","",22.25
```





### File: routes/compare.js

```javascript
const express = require('express');

const router = express.Router();
const { readCSV, validateURL } = require('../utils/csvReader');
const { scrapeBaseProduct } = require('../utils/baseScraper');
const fetchSerpResults = require('../utils/serpFetcher');
const scrapeCompetitor = require('../utils/competitorScraper');
const { readPublicSheet } = require('../utils/publicSheetReader');
const { extractLdAttributes } = require('../utils/jsonLdParser');
const { generateCSV, createOutputData } = require('../utils/csvGenerator');

router.post('/compare', async (req, res) => {
    try {
        console.log('[INIT] Received compare request');
        const globalStart = Date.now();
        let urls = [];
        const { type } = req.body;
        console.log(`[INFO] Input type: ${type}`);

        switch (type) {
            case 'sheet':
                if (!req.body.sheetId) return res.status(400).json({ error: 'Sheet ID required for sheet type' });
                console.log(`[STEP] Reading from Google Sheet (sheetId: ${req.body.sheetId}, gid: ${req.body.gid || 0})`);
                urls = await readPublicSheet(req.body.sheetId, req.body.gid || 0);
                break;

            case 'csv':
                if (!req.body.csvPath) return res.status(400).json({ error: 'CSV path required for CSV type' });
                console.log(`[STEP] Reading from CSV at path: ${req.body.csvPath}`);
                urls = await readCSV(req.body.csvPath);
                break;

            case 'url':
                if (!req.body.url) return res.status(400).json({ error: 'URL required for URL type' });
                console.log(`[STEP] Received direct URLs`);
                urls = Array.isArray(req.body.url) ? req.body.url : [req.body.url];
                break;

            default:
                return res.status(400).json({ error: 'Invalid type specified. Use "sheet", "csv", or "url"' });
        }

        console.log(`[INFO] Total URLs fetched: ${urls.length}`);
        const validUrls = urls.filter(url => {
            const isValid = validateURL(url);
            if (!isValid) console.warn(`[WARN] Invalid URL skipped: ${url}`);
            return isValid;
        });

        console.log(`[INFO] Valid URLs to process: ${validUrls.length}`);
        if (validUrls.length === 0) return res.status(400).json({ error: 'No valid URLs provided' });

        const allResults = [];
        const concurrencyLimit = 10;
        const batches = [];

        for (let i = 0; i < validUrls.length; i += concurrencyLimit) {
            batches.push(validUrls.slice(i, i + concurrencyLimit));
        }

        console.log(`[STEP] Starting batch processing: ${batches.length} batches`);

        for (const [batchIndex, batch] of batches.entries()) {
            console.log(`[BATCH ${batchIndex + 1}] Processing batch of ${batch.length} URLs`);
            const batchResults = await Promise.all(
                batch.map(async (url) => {
                    const urlStart = Date.now();
                    try {
                        console.log(`[URL] Processing base URL: ${url}`);
                        const baseStart = Date.now();
                        const baseProduct = await scrapeBaseProduct(url);

                        const baseTime = (Date.now() - baseStart) / 1000;
                        console.log(`[TIME] Base scrape for ${url} took ${baseTime}s`);
                        if (!baseProduct) {
                            console.warn(`[WARN] Failed to scrape base product: ${url}`);
                            return null;
                        }

                        console.log(`[SCRAPE] Base product scraped: ${baseProduct.name || baseProduct.searchTerm}`);
                        const excludeDomain = new URL(url).hostname;

                        const serpStart = Date.now();
                        const serpResults = await fetchSerpResults(baseProduct.searchTerm, excludeDomain);
                        const serpTime = (Date.now() - serpStart) / 1000;
                        console.log(`[TIME] SERP fetch for ${url} took ${serpTime}s`);

                        if (!serpResults || serpResults.length === 0) {
                            console.warn(`[WARN] No SERP results for: ${url}`);
                            return null;
                        }
                        console.log(`[SERP] ${serpResults.length} competitor URLs found for: ${url}`);

                        const competitors = [];
                        for (const result of serpResults) {
                            try {
                                await new Promise(resolve => setTimeout(resolve, 1000));
                                const compStart = Date.now();
                                console.log(`[COMP] Scraping competitor: ${result.url}`);
                                const compData = await scrapeCompetitor(result.url);
                                const compTime = (Date.now() - compStart) / 1000;
                                console.log(`[TIME] Competitor scrape for ${result.url} took ${compTime}s`);

                                if (!compData) {
                                    console.warn(`[WARN] No competitor data: ${result.url}`);
                                    continue;
                                }

                                const attributes = extractLdAttributes(compData.jsonLd);
                                competitors.push({ ...result, ...compData, attributes });

                                console.log(`[COMP] Competitor scraped: ${result.url}`);
                            } catch (error) {
                                console.error(`[ERROR] Competitor scrape failed: ${result.url}`, error.message);
                                continue;
                            }
                        }

                        const urlTime = (Date.now() - urlStart) / 1000;
                        console.log(`[TIME] Total time for ${url} took ${urlTime}s`);

                        return { baseProduct, competitors };
                    } catch (error) {
                        console.error(`[ERROR] Failed processing URL: ${url}`, error.message);
                        return null;
                    }
                })
            );

            allResults.push(...batchResults.filter(Boolean));
            console.log(`[BATCH ${batchIndex + 1}] Completed`);
        }

        console.log('[STEP] Generating output CSV');
        const outputData = allResults.flatMap(result =>
            result ? createOutputData(result.baseProduct, result.competitors) : []
        );

        if (outputData.length === 0) {
            console.warn('[WARN] No valid output data generated');
            return res.status(404).json({ error: 'No valid results generated' });
        }

        const csvPath = generateCSV(outputData, `results_${Date.now()}.csv`);
        console.log(`[DONE] CSV file created: ${csvPath}`);

        console.log(`[TOTAL TIME] All URLs processed in ${(Date.now() - globalStart) / 1000}s`);

        res.download(csvPath, (err) => {
            if (err) console.error('[ERROR] Download failed:', err);
        });

    } catch (error) {
        console.error('[ERROR] Internal server error:', error);
        res.status(500).json({
            error: error.message,
            stack: process.env.NODE_ENV === 'development' ? error.stack : undefined
        });
    }
});

module.exports = router;

```





### File: utils/attributeExtractor.js

```javascript
//
// Add to src/utils/attributeExtractor.js
const extractUniversalAttributes = ($) => {
    const attrs = {};

    // Price extraction from common patterns
    const priceSelectors = [
        '[itemprop="price"]',
        '.price',
        '.product-price',
        '[data-price]'
    ];

    priceSelectors.some(sel => {
        const priceText = $(sel).first().text();
        const priceMatch = priceText.match(/\$?(\d+\.\d{2})/);
        if (priceMatch) attrs.price = priceMatch[1];
        return !!priceMatch;
    });

    // Brand extraction
    const brandSelectors = [
        '[itemprop="brand"]',
        '[data-brand]',
        '.product-brand'
    ];

    brandSelectors.some(sel => {
        const brand = $(sel).first().text().trim();
        if (brand) attrs.brand = brand;
        return !!brand;
    });

    return attrs;
};

```





### File: utils/baseScraper.js

```javascript
const puppeteer = require('puppeteer');

let browser;

const getBrowser = async () => {
    if (!browser) {
        browser = await puppeteer.launch({ headless: true });
    }
    return browser;
};

const scrapeBaseProduct = async (url) => {
    const browser = await getBrowser();
    const page = await browser.newPage();
    await page.setUserAgent(process.env.USER_AGENT);
    await page.goto(url, { waitUntil: 'domcontentloaded' });

    const image = await page.$eval('a.product-image.col-xs-12 img', img => img.src).catch(() => '');
    const title = await page.title();
    const metaDescription = await page.$eval('meta[name="description"]', el => el.content).catch(() => '');
    const metaKeywords = await page.$eval('meta[name="keywords"]', el => el.content).catch(() => '');

    await page.close();

    return {
        url,
        title,
        metaDescription,
        metaKeywords,
        image,
        searchTerm: title,
        name: title
    };
};

const closeBrowser = async () => {
    if (browser) {
        await browser.close();
        browser = null;
    }
};

module.exports = { scrapeBaseProduct, closeBrowser };

```





### File: utils/batchProcessor.js

```javascript
// Add to src/controllers/batchProcessor.js
const processBatch = async (urls, batchSize = 5) => {
    const results = [];
    const limiter = new Bottleneck({
        maxConcurrent: batchSize,
        minTime: 1000 // Rate limiting
    });

    await Promise.all(urls.map(url =>
        limiter.schedule(async () => {
            try {
                const baseProduct = await scrapeBaseProduct(url);
                const serpResults = await fetchSerpResults(baseProduct.searchTerm);

                const competitors = await Promise.all(
                    serpResults.map(result =>
                        scrapeCompetitor(result.url)
                            .then(compData => ({
                                ...result,
                                ...compData,
                                similarity: calculateSimilarity(baseProduct, compData)
                            }))
                    )
                );

                results.push({
                    baseProduct,
                    competitors: competitors.sort((a, b) => b.similarity - a.similarity)
                });
            } catch (error) {
                console.error(`Failed processing ${url}:`, error);
            }
        })
    );

    return results;
};

```





### File: utils/competitorScraper.js

```javascript
const axios = require('axios');
const cheerio = require('cheerio');
const { extractJsonLd } = require('./jsonLdParser');

// List of realistic user agents
const USER_AGENTS = [
    'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36',
    'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36',
    'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:89.0) Gecko/20100101 Firefox/89.0',
    'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/14.0.3 Safari/605.1.15'
];

// List of referrers
const REFERRERS = [
    'https://www.google.com/',
    'https://www.bing.com/',
    'https://www.yahoo.com/',
    'https://www.duckduckgo.com/'
];

const getRandomHeader = () => {
    return {
        'User-Agent': USER_AGENTS[Math.floor(Math.random() * USER_AGENTS.length)],
        'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8',
        'Accept-Language': 'en-US,en;q=0.5',
        'Accept-Encoding': 'gzip, deflate, br',
        'Connection': 'keep-alive',
        'Referer': REFERRERS[Math.floor(Math.random() * REFERRERS.length)],
        'DNT': '1',
        'Upgrade-Insecure-Requests': '1'
    };
};

const cleanHTML = (html) => {
    const $ = cheerio.load(html);

    // Remove unnecessary elements
    $('script, style, header, footer, nav, iframe, noscript').remove();

    // Remove classes and IDs
    $('*').each(function() {
        $(this).removeAttr('class');
        $(this).removeAttr('id');
    });

    // Clean text
    let text = $('body').text()
        .replace(/\s+/g, ' ')
        .replace(/[^\w\s]/gi, '')
        .trim();

    return text;
};

const scrapeWithRetry = async (url, retries = 3, delayMs = 2000) => {
    for (let i = 0; i < retries; i++) {
        try {
            const response = await axios.get(url, {
                headers: getRandomHeader(),
                timeout: 15000, // Increased timeout
                maxRedirects: 5,
                validateStatus: (status) => status >= 200 && status < 400 // Accept 3xx redirects
            });

            if (response.status === 200) {
                return response;
            } else if (response.status === 403 || response.status === 404) {
                console.warn(`Attempt ${i + 1}: Received status ${response.status} for ${url}`);
                if (i === retries - 1) throw new Error(`Failed after ${retries} attempts with status ${response.status}`);
            }
        } catch (error) {
            console.warn(`Attempt ${i + 1} failed for ${url}: ${error.message}`);
            if (i === retries - 1) throw error;
        }

        // Exponential backoff
        await new Promise(resolve => setTimeout(resolve, delayMs * (i + 1)));
    }
};

const scrapeCompetitor = async (url) => {
    try {
        const response = await scrapeWithRetry(url);
        const $ = cheerio.load(response.data);

        const metaTitle = $('title').text().trim();
        const metaDescription = $('meta[name="description"]').attr('content') || '';
        const bodyText = cleanHTML(response.data);
        const wordCount = bodyText.split(/\s+/).length;
        const jsonLd = extractJsonLd(response.data);

        return {
            url,
            metaTitle,
            metaDescription,
            wordCount,
            jsonLd,
            rawHTML: response.data
        };
    } catch (error) {
        console.error(`Final scraping failed for ${url}: ${error.message}`);
        return null;
    }
};

module.exports = scrapeCompetitor;

```





### File: utils/csvGenerator.js

```javascript
const { Parser } = require('json2csv');
const fs = require('fs');
const path = require('path');

const generateCSV = (data, filename = 'output.csv') => {
    try {
        const outputDir = path.join(__dirname, '../output');
        if (!fs.existsSync(outputDir)) fs.mkdirSync(outputDir);

        const filePath = path.join(outputDir, filename);
        const parser = new Parser();
        const csv = parser.parse(data);

        fs.writeFileSync(filePath, csv);
        return filePath;
    } catch (error) {
        throw new Error(`CSV generation failed: ${error.message}`);
    }
};

const createOutputData = (baseProduct, competitors) => {
    return competitors.map(comp => ({
        base_url: baseProduct.url,
        search_term: baseProduct.searchTerm,
        result_type: comp.type,
        competitor_url: comp.url,
        similarity_score: comp.similarityScore || 'N/A',
        word_count: comp.wordCount,
        json_ld_found: comp.jsonLd.length > 0 ? 'Yes' : 'No',
        brand: comp.attributes.brand || '',
        model: comp.attributes.model || '',
        gtin: comp.attributes.gtin || '',
        price: comp.attributes.price || ''
    }));
};

module.exports = { generateCSV, createOutputData };

```





### File: utils/csvReader.js

```javascript
const csv = require('csv-parser');
const fs = require('fs');

const readCSV = (filePath) => {
    return new Promise((resolve, reject) => {
        const urls = [];
        fs.createReadStream(filePath)
            .pipe(csv())
            .on('data', (row) => urls.push(row.url))
            .on('end', () => resolve(urls))
            .on('error', reject);
    });
};

const validateURL = (url) => {
    try {
        new URL(url);
        return true;
    } catch {
        return false;
    }
};

module.exports = { readCSV, validateURL };

```





### File: utils/gtinValidator.js

```javascript
// Add to src/utils/gtinValidator.js
const validateGTIN = (gtin) => {
    if (!/^\d+$/.test(gtin)) return false;

    const digits = gtin.split('').map(Number);
    const checkDigit = digits.pop();

    let sum = 0;
    digits.forEach((d, i) => {
        sum += d * (i % 2 === 0 ? 3 : 1);
    });

    const calculatedCheck = (10 - (sum % 10)) % 10;
    return checkDigit === calculatedCheck;
};

```





### File: utils/imageComparator.js

```javascript
// Add to src/utils/imageComparator.js
const compareImages = async (baseImageUrl, compImageUrl) => {
    try {
        // Use perceptual hashing for quick comparison
        const response = await axios.post('https://api.imagga.com/v2/hashes', {
            image_url: compImageUrl,
            reference_image_url: baseImageUrl
        }, {
            auth: {
                username: process.env.IMAGGA_KEY,
                password: process.env.IMAGGA_SECRET
            }
        });

        return response.data.similarity > 80; // Threshold
    } catch {
        return false;
    }
};

```





### File: utils/jsonLdParser.js

```javascript
const cheerio = require('cheerio');

const extractJsonLd = (html) => {
    const $ = cheerio.load(html);
    const ldScripts = $('script[type="application/ld+json"]');
    const jsonLd = [];

    ldScripts.each((i, el) => {
        try {
            const content = $(el).html();
            const parsed = JSON.parse(content);
            jsonLd.push(parsed);
        } catch (e) {
            // Skip invalid JSON
        }
    });

    return jsonLd;
};

// In src/utils/jsonLdParser.js
const extractLdAttributes = (jsonLd) => {
    const attributes = { brand: '', model: '', gtin: '', price: '' };

    jsonLd.forEach(ld => {
        try {
            if (ld['@type'] === 'Product' || ld['@type']?.includes('Product')) {
                attributes.brand = ld.brand?.name || ld.brand || attributes.brand;
                attributes.model = ld.model || attributes.model;
                attributes.gtin = ld.gtin || attributes.gtin;
                attributes.price = ld.offers?.price ||
                    ld.offers?.[0]?.price ||
                    ld.price ||
                    attributes.price;
            }
        } catch (e) {
            console.error('JSON-LD parse error:', e);
        }
    });

    return attributes;
};
// Enhance src/utils/jsonLdParser.js
const parseProductSchema = (jsonLd) => {
    const product = jsonLd.find(item =>
        item['@type'] === 'Product' ||
        (Array.isArray(item['@type']) && item['@type'].includes('Product'))
    );

    if (!product) return null;

    return {
        gtin: product.gtin13 || product.gtin12 || product.gtin14 || product.gtin8,
        brand: product.brand?.name || product.brand,
        model: product.model || product.sku,
        price: product.offers?.price || product.offers?.[0]?.price,
        image: product.image?.url || product.image
    };
};
module.exports = { extractJsonLd, extractLdAttributes, parseProductSchema };

```





### File: utils/productMatcher.js

```javascript
// Add to src/utils/productMatcher.js
const calculateSimilarity = (baseProduct, competitor) => {
    // Weighted scoring (adjust weights as needed)
    const weights = {
        title: 0.4,
        brand: 0.2,
        model: 0.15,
        gtin: 0.15,
        price: 0.1
    };

    let score = 0;

    // Title similarity (Levenshtein distance)
    score += stringSimilarity.compareTwoStrings(
        baseProduct.title.toLowerCase(),
        competitor.metaTitle.toLowerCase()
    ) * weights.title;

    // Exact match bonuses
    if (baseProduct.brand && competitor.attributes.brand) {
        score += (baseProduct.brand === competitor.attributes.brand) ? weights.brand : 0;
    }

    if (baseProduct.model && competitor.attributes.model) {
        score += (baseProduct.model === competitor.attributes.model) ? weights.model : 0;
    }

    if (baseProduct.gtin && competitor.attributes.gtin) {
        score += (baseProduct.gtin === competitor.attributes.gtin) ? weights.gtin : 0;
    }

    return Math.min(Math.round(score * 100), 100); // Cap at 100
};

```





### File: utils/publicSheetReader.js

```javascript
const axios = require('axios');
const csv = require('csv-parser');
const { Readable } = require('stream');

async function readPublicSheet(sheetId, gid = 0) {
    const csvUrl = `https://docs.google.com/spreadsheets/d/${sheetId}/export?format=csv&gid=${gid}`;

    try {
        const response = await axios.get(csvUrl, {
            responseType: 'stream'
        });

        return new Promise((resolve, reject) => {
            const results = [];
            const stream = Readable.from(response.data)
                .pipe(csv())
                .on('data', (row) => results.push(row.URL)) // Assuming column is named "URL"
                .on('end', () => resolve(results))
                .on('error', reject);
        });
    } catch (error) {
        console.error('Error reading public sheet:', error.message);
        throw error;
    }
}

module.exports = { readPublicSheet };

```





### File: utils/serpFetcher.js

```javascript
require('dotenv').config();
const axios = require('axios');

const fetchSerpResults = async (query, excludeDomain) => {
    const data = JSON.stringify({ q: query });

    const config = {
        method: 'post',
        maxBodyLength: Infinity,
        url: 'https://google.serper.dev/search',
        headers: {
            'X-API-KEY': process.env.SERP_API_KEY,
            'Content-Type': 'application/json'
        },
        data
    };

    try {
        const response = await axios.request(config);
        const result = response.data;

        const organicLimit = parseInt(process.env.ORGANIC_LIMIT || 5);
        const shoppingLimit = parseInt(process.env.SHOPPING_LIMIT || 3);

        const organicResults = (result.organic || [])
            .filter(r => !r.link.includes(excludeDomain))
            .slice(0, organicLimit)
            .map(r => ({
                type: 'organic',
                url: r.link,
                title: r.title,
                snippet: r.snippet
            }));

        const shoppingResults = (result.shopping || [])
            .slice(0, shoppingLimit)
            .map(r => ({
                type: 'shopping',
                url: r.link,
                title: r.title,
                price: r.price
            }));

        return [...organicResults, ...shoppingResults];
    } catch (err) {
        console.error('Serper fetch error:', err.message);
        return [];
    }
};

module.exports = fetchSerpResults;

```





```





### File: src/output/results_1754774356418.csv

```
"base_url","search_term","result_type","competitor_url","similarity_score","word_count","prodImage","compImage","json_ld_found","brand","model","gtin","price"
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://mms.mckesson.com/product/1187707/McKesson-Brand-87-50SG",0.953125,1442,"https://cf1.bettymills.com/store/images/product/500/MON1187707.JPG","https://imgcdn.mckesson.com/CumulusWeb/Images/High_Res/1187707_front.jpg","Yes","McKesson","87-50SG","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://mms.mckesson.com/catalog?node=31078795+26096129+32387901&query=1&id=MTIqVDZuSnp3cWZpMmcqemZvcGtPQWhaLVZRRjVSY1BjOVJvNEh4Y185aFFscWtLTWVEMmdOT0RmQSo%2A&sort=Po","N/A",1359,"https://cf1.bettymills.com/store/images/product/500/MON1187707.JPG","https://mms.mckesson.com/assets/img/footer-bg-ele.svg","No","","","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://mms.mckesson.com/product/1187710/McKesson-Brand-87-320",0.0625,1339,"https://cf1.bettymills.com/store/images/product/500/MON1187707.JPG","https://imgcdn.mckesson.com/CumulusWeb/Images/High_Res/1187710_ppkgleft.jpg","Yes","McKesson","87-320","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://www.wholesalepoint.com/product/McKesson-87-50SG-PK.aspx?srsltid=AfmBOooTase3EABmxeMIIFPhLclMbdLlIVowpJ4asQfnpHerwv7TFTIt","N/A",6297,"https://cf1.bettymills.com/store/images/product/500/MON1187707.JPG","https://www.wholesalepoint.com/mm5/","No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - Betty Mills","organic","https://archive.org/stream/NEW_1/NEW.txt&ld=20140121&ap=2&app=","N/A",327316,"https://cf1.bettymills.com/store/images/product/500/GDHGH-4-00.JPG","https://athena.archive.org/0.gif?kind=track_js&track_js_case=control&cache_bust=1200345741","No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - Betty Mills","organic","https://www.avantorsciences.com/us/en/category/27703728/formalin",0,1,"https://cf1.bettymills.com/store/images/product/500/MON887505EA.JPG","https://digitalassets.avantorsciences.com/adaptivemedia/rendition?id=aad6bcccd75291201cb98df0ebf19f38d8b6e2d8&vid=c349f7513dd84533adee23ad4c3fb41e2df6ad10&prid=web&clid=SAPDAM","No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - Betty Mills","organic","https://www.weberscientific.com/weber-scientific-formalin-10-neutral-buffered-solution?srsltid=AfmBOophQwg_Co5sEtw3WXIFS4phEHufVopfwSFiBON4NfhGyh1zmx1y",0.25,2383,"https://cf1.bettymills.com/store/images/product/500/MON887505EA.JPG","https://d163axztg8am2h.cloudfront.net/static/img/ca/18/6a60fc70047b8a8c77b25f57ad3a.webp","Yes","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.shopprudentialuniforms.com/men-39-s-industrial-color-block-short-45-sleeve-shirt/2727938/p","N/A",3868,"https://cf1.bettymills.com/store/images/product/500/VFI24BKER.JPG","https://test10.azureedge.net/images/42826/siteseal_gd_3_h_d_m.gif","No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.usaworkuniforms.com/products/dickies-s-s-industrial-color-block-shirt-24?srsltid=AfmBOoqrtbEIakFDdV5xizt51LHZpIXx3wSahpW6PH-yoIId9CUCOO1o",0.671875,11727,"https://cf1.bettymills.com/store/images/product/500/VFI24BKER.JPG","http://www.usaworkuniforms.com/cdn/shop/products/24BKCH_800x.jpg?v=1748853577","No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.classiccustomuniforms.com/men-39-s-industrial-color-block-short-45-sleeve-shirt/2727938/p","N/A",2504,"https://cf1.bettymills.com/store/images/product/500/VFI24BKER.JPG","https://verify.authorize.net/anetseal/images/secure90x72.gif","Yes","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://www.rehabmart.com/product/nellcor-oxisensor-ii-oxygen-transducer-29770.html?srsltid=AfmBOoofibmpOvR0395AkVoXdl0aCkiXDQOgmK0GagfpeNDb0OC59gM_","N/A",2277,"https://cf1.bettymills.com/store/images/product/500/MON447812.JPG","https://image.rehabmart.com/include-mt/img-resize.asp?output=webp&path=/imagesfromrd/2017-06-30_13-31-40.jpg&newwidth=740&quality=80","Yes","McKesson","","","40.38"
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://www.blowoutmedical.com/oximax-max-n-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOorGzl3dfTcH3DKQ8-bc3sgcHxW_yyIQfb_fA7N3iNlZE818SRUD",0,6330,"https://cf1.bettymills.com/store/images/product/500/MON447812.JPG","https://www.blowoutmedical.com/media/catalog/product/cache/4257d56322b92cd1475d45390f3d75e4/n/p/npbmaxn.png","Yes","Mallinckrodt","","",697.71
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://www.vitalitymedical.com/oximax-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOoo20Y8Alp3BwWPPt2eJdsvbEgwac008ptX8r0LM_RjUXgyWz9rw",0,21101,"https://cf1.bettymills.com/store/images/product/500/MON447812.JPG","https://www.vitalitymedical.com/media/catalog/product/cache/de6c645b4ba0a0945c43c821ae2a0ac4/m/a/max-n.png","Yes","Mallinckrodt","","",22.25
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://honestmed.com/shop/Medical-Facility/Diagnostic-Instruments-Equipment/Oximeters/M114669?srsltid=AfmBOopnE1GQVbxJiJfPb0fjF95LuUnhOcOyLBM7ptYcvIZdbdDZfXWr",0,4235,"https://cf1.bettymills.com/store/images/product/500/MON447812.JPG","https://d3qbod4c9309eq.cloudfront.net/assets/images/instagram.webp","Yes","","","",""
```





### File: src/routes/compare.js

```javascript
const express = require('express');

const router = express.Router();
const { readCSV, validateURL } = require('../utils/csvReader');
const { scrapeBaseProduct } = require('../utils/baseScraper');
const fetchSerpResults = require('../utils/serpFetcher');
const scrapeCompetitor = require('../utils/competitorScraper');
const { compareImages } = require('../utils/imageComparator');
const { readPublicSheet } = require('../utils/publicSheetReader');
const { extractLdAttributes } = require('../utils/jsonLdParser');
const { generateCSV, createOutputData } = require('../utils/csvGenerator');

router.post('/compare', async (req, res) => {
    try {
        console.log('[INIT] Received compare request');
        const globalStart = Date.now();
        let urls = [];
        const { type } = req.body;
        console.log(`[INFO] Input type: ${type}`);

        switch (type) {
            case 'sheet':
                if (!req.body.sheetId) return res.status(400).json({ error: 'Sheet ID required for sheet type' });
                console.log(`[STEP] Reading from Google Sheet (sheetId: ${req.body.sheetId}, gid: ${req.body.gid || 0})`);
                urls = await readPublicSheet(req.body.sheetId, req.body.gid || 0);
                break;

            case 'csv':
                if (!req.body.csvPath) return res.status(400).json({ error: 'CSV path required for CSV type' });
                console.log(`[STEP] Reading from CSV at path: ${req.body.csvPath}`);
                urls = await readCSV(req.body.csvPath);
                break;

            case 'url':
                if (!req.body.url) return res.status(400).json({ error: 'URL required for URL type' });
                console.log(`[STEP] Received direct URLs`);
                urls = Array.isArray(req.body.url) ? req.body.url : [req.body.url];
                break;

            default:
                return res.status(400).json({ error: 'Invalid type specified. Use "sheet", "csv", or "url"' });
        }

        console.log(`[INFO] Total URLs fetched: ${urls.length}`);
        const validUrls = urls.filter(url => {
            const isValid = validateURL(url);
            if (!isValid) console.warn(`[WARN] Invalid URL skipped: ${url}`);
            return isValid;
        });

        console.log(`[INFO] Valid URLs to process: ${validUrls.length}`);
        if (validUrls.length === 0) return res.status(400).json({ error: 'No valid URLs provided' });

        const allResults = [];
        const concurrencyLimit = 10;
        const batches = [];

        for (let i = 0; i < validUrls.length; i += concurrencyLimit) {
            batches.push(validUrls.slice(i, i + concurrencyLimit));
        }

        console.log(`[STEP] Starting batch processing: ${batches.length} batches`);

        for (const [batchIndex, batch] of batches.entries()) {
            console.log(`[BATCH ${batchIndex + 1}] Processing batch of ${batch.length} URLs`);
            const batchResults = await Promise.all(
                batch.map(async (url) => {
                    const urlStart = Date.now();
                    try {
                        console.log(`[URL] Processing base URL: ${url}`);
                        const baseStart = Date.now();
                        const baseProduct = await scrapeBaseProduct(url);

                        const baseTime = (Date.now() - baseStart) / 1000;
                        console.log(`[TIME] Base scrape for ${url} took ${baseTime}s`);
                        if (!baseProduct) {
                            console.warn(`[WARN] Failed to scrape base product: ${url}`);
                            return null;
                        }

                        console.log(`[SCRAPE] Base product scraped: ${baseProduct.name || baseProduct.searchTerm}`);
                        const excludeDomain = new URL(url).hostname;

                        const serpStart = Date.now();
                        const serpResults = await fetchSerpResults(baseProduct.searchTerm, excludeDomain);
                        const serpTime = (Date.now() - serpStart) / 1000;
                        console.log(`[TIME] SERP fetch for ${url} took ${serpTime}s`);

                        if (!serpResults || serpResults.length === 0) {
                            console.warn(`[WARN] No SERP results for: ${url}`);
                            return null;
                        }
                        console.log(`[SERP] ${serpResults.length} competitor URLs found for: ${url}`);


                        const competitors = await Promise.all(
                            serpResults.map(async (result) => {
                                try {
                                    console.log(`[COMP] Scraping competitor: ${result.url}`);
                                    const compData = await scrapeCompetitor(result.url);
                                    if (!compData || !compData.compImage) {
                                        console.warn(`[WARN] No competitor image for: ${result.url}`);
                                        return null;
                                    }

                                    const similarityScore = await compareImages(baseProduct.image, compData.compImage);
                                    const attributes = extractLdAttributes(compData.jsonLd);

                                    return { ...result, ...compData, attributes, similarityScore };
                                } catch (error) {
                                    console.error(`[ERROR] Competitor scrape failed: ${result.url}`, error.message);
                                    return null;
                                }
                            })
                        );


                        const urlTime = (Date.now() - urlStart) / 1000;
                        console.log(`[TIME] Total time for ${url} took ${urlTime}s`);

                        return { baseProduct, competitors };
                    } catch (error) {
                        console.error(`[ERROR] Failed processing URL: ${url}`, error.message);
                        return null;
                    }
                })
            );

            allResults.push(...batchResults.filter(Boolean));
            console.log(`[BATCH ${batchIndex + 1}] Completed`);
        }

        console.log('[STEP] Generating output CSV');
        const outputData = allResults.flatMap(result =>
            result ? createOutputData(result.baseProduct, result.competitors) : []
        );

        if (outputData.length === 0) {
            console.warn('[WARN] No valid output data generated');
            return res.status(404).json({ error: 'No valid results generated' });
        }

        const csvPath = generateCSV(outputData, `results_${Date.now()}.csv`);
        console.log(`[DONE] CSV file created: ${csvPath}`);

        console.log(`[TOTAL TIME] All URLs processed in ${(Date.now() - globalStart) / 1000}s`);

        res.download(csvPath, (err) => {
            if (err) console.error('[ERROR] Download failed:', err);
        });

    } catch (error) {
        console.error('[ERROR] Internal server error:', error);
        res.status(500).json({
            error: error.message,
            stack: process.env.NODE_ENV === 'development' ? error.stack : undefined
        });
    }
});

module.exports = router;

```





### File: src/utils/attributeExtractor.js

```javascript
//
// Add to src/utils/attributeExtractor.js
const extractUniversalAttributes = ($) => {
    const attrs = {};

    // Price extraction from common patterns
    const priceSelectors = [
        '[itemprop="price"]',
        '.price',
        '.product-price',
        '[data-price]'
    ];

    priceSelectors.some(sel => {
        const priceText = $(sel).first().text();
        const priceMatch = priceText.match(/\$?(\d+\.\d{2})/);
        if (priceMatch) attrs.price = priceMatch[1];
        return !!priceMatch;
    });

    // Brand extraction
    const brandSelectors = [
        '[itemprop="brand"]',
        '[data-brand]',
        '.product-brand'
    ];

    brandSelectors.some(sel => {
        const brand = $(sel).first().text().trim();
        if (brand) attrs.brand = brand;
        return !!brand;
    });

    return attrs;
};

```





### File: src/utils/baseScraper.js

```javascript
const puppeteer = require('puppeteer');

let browser;

const getBrowser = async () => {
    if (!browser) {
        browser = await puppeteer.launch({ headless: true });
    }
    return browser;
};

const scrapeBaseProduct = async (url) => {
    const browser = await getBrowser();
    const page = await browser.newPage();
    await page.setUserAgent(process.env.USER_AGENT);
    await page.goto(url, { waitUntil: 'domcontentloaded' });

    const image = await page.$eval('a.product-image.col-xs-12 img', img => img.src).catch(() => '');
    const title = await page.title();
    const metaDescription = await page.$eval('meta[name="description"]', el => el.content).catch(() => '');
    const metaKeywords = await page.$eval('meta[name="keywords"]', el => el.content).catch(() => '');

    await page.close();

    return {
        url,
        title,
        metaDescription,
        metaKeywords,
        image,
        searchTerm: title,
        name: title
    };
};

const closeBrowser = async () => {
    if (browser) {
        await browser.close();
        browser = null;
    }
};

module.exports = { scrapeBaseProduct, closeBrowser };

```





### File: src/utils/batchProcessor.js

```javascript
// Add to src/controllers/batchProcessor.js
const processBatch = async (urls, batchSize = 5) => {
    const results = [];
    const limiter = new Bottleneck({
        maxConcurrent: batchSize,
        minTime: 1000 // Rate limiting
    });

    await Promise.all(urls.map(url =>
        limiter.schedule(async () => {
            try {
                const baseProduct = await scrapeBaseProduct(url);
                const serpResults = await fetchSerpResults(baseProduct.searchTerm);

                const competitors = await Promise.all(
                    serpResults.map(result =>
                        scrapeCompetitor(result.url)
                            .then(compData => ({
                                ...result,
                                ...compData,
                                similarity: calculateSimilarity(baseProduct, compData)
                            }))
                    )
                );

                results.push({
                    baseProduct,
                    competitors: competitors.sort((a, b) => b.similarity - a.similarity)
                });
            } catch (error) {
                console.error(`Failed processing ${url}:`, error);
            }
        })
    );

    return results;
};

```





### File: src/utils/competitorScraper.js

```javascript
const axios = require('axios');
const cheerio = require('cheerio');
const puppeteer = require('puppeteer');
const { extractJsonLd } = require('./jsonLdParser');

// Retry wrapper for network calls
const scrapeWithRetry = async (url, retries = 3, delayMs = 2000) => {
    for (let i = 0; i < retries; i++) {
        try {
            const response = await axios.get(url, {
                timeout: 15000,
                maxRedirects: 5,
                headers: {
                    'User-Agent': 'Mozilla/5.0',
                }
            });
            return response;
        } catch (e) {
            if (i === retries - 1) throw e;
            await new Promise(r => setTimeout(r, delayMs * (i + 1)));
        }
    }
};

// Image validity filter
const isImageValid = (src) => {
    if (!src) return false;
    const lower = src.toLowerCase();
    return !lower.endsWith('.svg') &&
        !lower.includes('logo') &&
        !lower.includes('icon') &&
        !lower.includes('banner') &&
        !lower.includes('placeholder') &&
        !lower.startsWith('data:image'); // skip base64 inline
};

// Parse size from attributes or inline style
const parseSize = (el, $) => {
    let w = parseInt($(el).attr('width')) || 0;
    let h = parseInt($(el).attr('height')) || 0;

    const style = $(el).attr('style');
    if (style) {
        const wMatch = style.match(/width\s*:\s*(\d+)px/i);
        const hMatch = style.match(/height\s*:\s*(\d+)px/i);
        if (wMatch) w = parseInt(wMatch[1]);
        if (hMatch) h = parseInt(hMatch[1]);
    }

    return w * h;
};

// Context boost if inside product/main sections
const isProductContext = (el, $) => {
    return $(el).parents('div[class*=product], section[class*=product], main, #content, .product-main, .product-image').length > 0;
};

// Recursively find product image in any JSON-LD structure
const findProductImageFromJsonLd = (data) => {
    if (!data) return null;
    if (Array.isArray(data)) {
        for (const item of data) {
            const img = findProductImageFromJsonLd(item);
            if (img) return img;
        }
    }
    if (typeof data === 'object') {
        if (data['@type'] && data['@type'].toLowerCase() === 'product' && data.image) {
            return Array.isArray(data.image) ? data.image[0] : data.image;
        }
        if (data['@graph']) return findProductImageFromJsonLd(data['@graph']);
    }
    return null;
};

// Get image src from element, supporting lazy-load & srcset
const getImageSrc = (el, $, baseUrl) => {
    let src = $(el).attr('src') ||
        $(el).attr('data-src') ||
        $(el).attr('data-lazy') ||
        $(el).attr('data-original') ||
        null;

    if (!src && $(el).attr('srcset')) {
        // Get largest image in srcset
        const parts = $(el).attr('srcset').split(',').map(s => s.trim().split(' ')[0]);
        src = parts[parts.length - 1];
    }

    if (!src) return null;

    try {
        return new URL(src, baseUrl).href;
    } catch {
        return null;
    }
};

// Main scrape function
const scrapeCompetitor = async (url) => {
    try {
        const response = await scrapeWithRetry(url);
        const $ = cheerio.load(response.data);

        const metaTitle = $('title').text().trim();
        const metaDescription = $('meta[name="description"]').attr('content') || '';
        const bodyText = $('body').text().replace(/\s+/g, ' ').trim();
        const wordCount = bodyText.split(/\s+/).length;
        const jsonLdRaw = extractJsonLd(response.data);

        const candidates = [];

        // Layer 1: og:image
        const ogImage = $('meta[property="og:image"]').attr('content');
        if (ogImage && isImageValid(ogImage)) {
            candidates.push({
                src: new URL(ogImage, url).href,
                score: 1000
            });
        }

        // Layer 2: JSON-LD Product
        const jsonLdImage = findProductImageFromJsonLd(jsonLdRaw);
        if (jsonLdImage && isImageValid(jsonLdImage)) {
            candidates.push({
                src: new URL(jsonLdImage, url).href,
                score: 950
            });
        }

        // Layer 3: All <img> tags with scoring
        $('img').each((_, el) => {
            const src = getImageSrc(el, $, url);
            if (!isImageValid(src)) return;

            const size = parseSize(el, $);
            if (size < 2000) return; // skip very small images

            const contextBoost = isProductContext(el, $) ? 200 : 0;
            candidates.push({
                src,
                score: size + contextBoost
            });
        });

        // Deduplicate by src
        const unique = {};
        for (const c of candidates) {
            if (!unique[c.src] || unique[c.src].score < c.score) {
                unique[c.src] = c;
            }
        }
        let sorted = Object.values(unique).sort((a, b) => b.score - a.score);

        // Layer 4: Puppeteer fallback if no candidates
        let compImage = sorted.length > 0 ? sorted[0].src : null;
        if (!compImage) {
            const browser = await puppeteer.launch({ headless: 'new', args: ['--no-sandbox'] });
            const page = await browser.newPage();
            await page.setUserAgent('Mozilla/5.0');
            await page.goto(url, { waitUntil: 'networkidle2', timeout: 20000 });

            // Try og:image dynamically
            const dynamicOg = await page.$eval('meta[property="og:image"]', el => el?.content || null).catch(() => null);
            if (dynamicOg && isImageValid(dynamicOg)) {
                compImage = new URL(dynamicOg, url).href;
            } else {
                // Grab largest visible image
                const imgs = await page.$$eval('img', els => els.map(el => {
                    const rect = el.getBoundingClientRect();
                    return {
                        src: el.src || el.dataset.src || null,
                        area: rect.width * rect.height
                    };
                }));
                const biggest = imgs.filter(i => i.src && !i.src.includes('logo') && !i.src.includes('icon'))
                    .sort((a, b) => b.area - a.area)[0];
                if (biggest) compImage = biggest.src;
            }

            await browser.close();
        }

        return {
            url,
            metaTitle,
            metaDescription,
            wordCount,
            compImage,
            jsonLd: jsonLdRaw,
            rawHTML: response.data
        };
    } catch (error) {
        console.error(`Scraping failed for ${url}: ${error.message}`);
        return null;
    }
};

module.exports = scrapeCompetitor;

```





### File: src/utils/csvGenerator.js

```javascript
const { Parser } = require('json2csv');
const fs = require('fs');
const path = require('path');

const generateCSV = (data, filename = 'output.csv') => {
    try {
        const outputDir = path.join(__dirname, '../output');
        if (!fs.existsSync(outputDir)) fs.mkdirSync(outputDir);

        const filePath = path.join(outputDir, filename);
        const parser = new Parser();
        const csv = parser.parse(data);

        fs.writeFileSync(filePath, csv);
        return filePath;
    } catch (error) {
        throw new Error(`CSV generation failed: ${error.message}`);
    }
};

const createOutputData = (baseProduct, competitors) => {
    return competitors
        .filter(Boolean) // remove null/undefined competitors
        .map(comp => ({
            base_url: baseProduct?.url || '',
            search_term: baseProduct?.searchTerm || '',
            result_type: comp?.type || '',
            competitor_url: comp?.url || '',
            similarity_score: comp?.similarityScore ?? 'N/A',
            word_count: comp?.wordCount ?? '',
            prodImage: baseProduct?.image || '',
            compImage: comp?.compImage || '',
            json_ld_found: Array.isArray(comp?.jsonLd) && comp.jsonLd.length > 0 ? 'Yes' : 'No',
            brand: comp?.attributes?.brand || '',
            model: comp?.attributes?.model || '',
            gtin: comp?.attributes?.gtin || '',
            price: comp?.attributes?.price || ''
        }));
};

module.exports = { generateCSV, createOutputData };

```





### File: src/utils/csvReader.js

```javascript
const csv = require('csv-parser');
const fs = require('fs');

const readCSV = (filePath) => {
    return new Promise((resolve, reject) => {
        const urls = [];
        fs.createReadStream(filePath)
            .pipe(csv())
            .on('data', (row) => urls.push(row.url))
            .on('end', () => resolve(urls))
            .on('error', reject);
    });
};

const validateURL = (url) => {
    try {
        new URL(url);
        return true;
    } catch {
        return false;
    }
};

module.exports = { readCSV, validateURL };

```





### File: src/utils/gtinValidator.js

```javascript
// Add to src/utils/gtinValidator.js
const validateGTIN = (gtin) => {
    if (!/^\d+$/.test(gtin)) return false;

    const digits = gtin.split('').map(Number);
    const checkDigit = digits.pop();

    let sum = 0;
    digits.forEach((d, i) => {
        sum += d * (i % 2 === 0 ? 3 : 1);
    });

    const calculatedCheck = (10 - (sum % 10)) % 10;
    return checkDigit === calculatedCheck;
};

```





### File: src/utils/imageComparator.js

```javascript
const { imageHash } = require('image-hash');
const { promisify } = require('util');
const hashImage = promisify(imageHash);
const hamming = require('hamming-distance');

const compareImages = async (baseImageUrl, compImageUrl) => {
    if (!baseImageUrl || !compImageUrl) {
        console.warn('Missing image URLs for comparison');
        return null;
    }

    try {
        console.log(`Comparing base image: ${baseImageUrl} with: ${compImageUrl}`);

        // Hash both images in parallel for speed
        const [baseHash, compHash] = await Promise.all([
            hashImage(baseImageUrl, 16, true),
            hashImage(compImageUrl, 16, true)
        ]);

        // Ensure both hashes are strings of same length
        if (!baseHash || !compHash || baseHash.length !== compHash.length) {
            console.warn(`Invalid hash generated for: ${compImageUrl}`);
            return null;
        }

        // Compute similarity
        const similarity = 1 - (hamming(baseHash, compHash) / baseHash.length);

        // Clamp to 0–1 to prevent negative or >1 values
        const safeSimilarity = Math.max(0, Math.min(1, similarity));

        console.log(`Similarity score: ${safeSimilarity}`);
        return safeSimilarity;
    } catch (err) {
        console.error(`Image comparison failed: ${err.message}`);
        return null;
    }
};

module.exports = { compareImages };

```





### File: src/utils/jsonLdParser.js

```javascript
const cheerio = require('cheerio');

const extractJsonLd = (html) => {
    const $ = cheerio.load(html);
    const ldScripts = $('script[type="application/ld+json"]');
    const jsonLd = [];

    ldScripts.each((i, el) => {
        try {
            const content = $(el).html();
            const parsed = JSON.parse(content);
            jsonLd.push(parsed);
        } catch (e) {
            // Skip invalid JSON
        }
    });

    return jsonLd;
};

// In src/utils/jsonLdParser.js
const extractLdAttributes = (jsonLd) => {
    const attributes = { brand: '', model: '', gtin: '', price: '' };

    jsonLd.forEach(ld => {
        try {
            if (ld['@type'] === 'Product' || ld['@type']?.includes('Product')) {
                attributes.brand = ld.brand?.name || ld.brand || attributes.brand;
                attributes.model = ld.model || attributes.model;
                attributes.gtin = ld.gtin || attributes.gtin;
                attributes.price = ld.offers?.price ||
                    ld.offers?.[0]?.price ||
                    ld.price ||
                    attributes.price;
            }
        } catch (e) {
            console.error('JSON-LD parse error:', e);
        }
    });

    return attributes;
};
// Enhance src/utils/jsonLdParser.js
const parseProductSchema = (jsonLd) => {
    const product = jsonLd.find(item =>
        item['@type'] === 'Product' ||
        (Array.isArray(item['@type']) && item['@type'].includes('Product'))
    );

    if (!product) return null;

    return {
        gtin: product.gtin13 || product.gtin12 || product.gtin14 || product.gtin8,
        brand: product.brand?.name || product.brand,
        model: product.model || product.sku,
        price: product.offers?.price || product.offers?.[0]?.price,
        image: product.image?.url || product.image
    };
};
module.exports = { extractJsonLd, extractLdAttributes, parseProductSchema };

```





### File: src/utils/productMatcher.js

```javascript
// Add to src/utils/productMatcher.js
const calculateSimilarity = (baseProduct, competitor) => {
    // Weighted scoring (adjust weights as needed)
    const weights = {
        title: 0.4,
        brand: 0.2,
        model: 0.15,
        gtin: 0.15,
        price: 0.1
    };

    let score = 0;

    // Title similarity (Levenshtein distance)
    score += stringSimilarity.compareTwoStrings(
        baseProduct.title.toLowerCase(),
        competitor.metaTitle.toLowerCase()
    ) * weights.title;

    // Exact match bonuses
    if (baseProduct.brand && competitor.attributes.brand) {
        score += (baseProduct.brand === competitor.attributes.brand) ? weights.brand : 0;
    }

    if (baseProduct.model && competitor.attributes.model) {
        score += (baseProduct.model === competitor.attributes.model) ? weights.model : 0;
    }

    if (baseProduct.gtin && competitor.attributes.gtin) {
        score += (baseProduct.gtin === competitor.attributes.gtin) ? weights.gtin : 0;
    }

    return Math.min(Math.round(score * 100), 100); // Cap at 100
};

```





### File: src/utils/publicSheetReader.js

```javascript
const axios = require('axios');
const csv = require('csv-parser');
const { Readable } = require('stream');

async function readPublicSheet(sheetId, gid = 0) {
    const csvUrl = `https://docs.google.com/spreadsheets/d/${sheetId}/export?format=csv&gid=${gid}`;

    try {
        const response = await axios.get(csvUrl, {
            responseType: 'stream'
        });

        return new Promise((resolve, reject) => {
            const results = [];
            const stream = Readable.from(response.data)
                .pipe(csv())
                .on('data', (row) => results.push(row.URL)) // Assuming column is named "URL"
                .on('end', () => resolve(results))
                .on('error', reject);
        });
    } catch (error) {
        console.error('Error reading public sheet:', error.message);
        throw error;
    }
}

module.exports = { readPublicSheet };

```





### File: src/utils/serpFetcher.js

```javascript
require('dotenv').config();

const axios = require('axios');

const fetchSerpResults = async (query, excludeDomain) => {
    const data = JSON.stringify({ q: query });

    const config = {
        method: 'post',
        maxBodyLength: Infinity,
        url: 'https://google.serper.dev/search',
        headers: {
            'X-API-KEY': process.env.SERP_API_KEY,
            'Content-Type': 'application/json'
        },
        data
    };

    try {
        const response = await axios.request(config);
        const result = response.data;

        const organicLimit = parseInt(process.env.ORGANIC_LIMIT || 5);
        const shoppingLimit = parseInt(process.env.SHOPPING_LIMIT || 3);

        const organicResults = (result.organic || [])
            .filter(r => !r.link.includes(excludeDomain))
            .slice(0, organicLimit)
            .map(r => ({
                type: 'organic',
                url: r.link,
                title: r.title,
                snippet: r.snippet
            }));

        const shoppingResults = (result.shopping || [])
            .slice(0, shoppingLimit)
            .map(r => ({
                type: 'shopping',
                url: r.link,
                title: r.title,
                price: r.price
            }));

        return [...organicResults, ...shoppingResults];
    } catch (err) {
        console.error('Serper fetch error:', err.message);
        return [];
    }
};

module.exports = fetchSerpResults;

```





```





### File: input.csv

```

```





### File: package.json

```json
{
  "name": "product-compare",
  "version": "1.0.0",
  "main": "src/app.js",
  "scripts": {
    "start": "nodemon src/app.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "axios": "^1.11.0",
    "bottleneck": "^2.19.5",
    "cheerio": "^1.1.2",
    "csv-parser": "^3.2.0",
    "dotenv": "^17.2.1",
    "express": "^5.1.0",
    "hamming-distance": "^1.0.0",
    "image-hash": "^5.3.2",
    "imagga": "^0.1.2",
    "json2csv": "^6.0.0-alpha.2",
    "puppeteer": "^24.16.0",
    "serpapi": "^2.2.1",
    "string-similarity": "^4.0.4"
  }
}

```





### File: src/app.js

```javascript
require('dotenv').config();

const express = require('express');
const app = express();
const compareRoute = require('./routes/compare');

app.use(express.json());

app.use('/api', compareRoute);

// Error handling middleware
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({ error: 'Internal Server Error' });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});

```





### File: src/output/results_1754774356418.csv

```
"base_url","search_term","result_type","competitor_url","similarity_score","word_count","prodImage","compImage","json_ld_found","brand","model","gtin","price"
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://mms.mckesson.com/product/1187707/McKesson-Brand-87-50SG",0.953125,1442,"https://cf1.bettymills.com/store/images/product/500/MON1187707.JPG","https://imgcdn.mckesson.com/CumulusWeb/Images/High_Res/1187707_front.jpg","Yes","McKesson","87-50SG","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://mms.mckesson.com/catalog?node=31078795+26096129+32387901&query=1&id=MTIqVDZuSnp3cWZpMmcqemZvcGtPQWhaLVZRRjVSY1BjOVJvNEh4Y185aFFscWtLTWVEMmdOT0RmQSo%2A&sort=Po","N/A",1359,"https://cf1.bettymills.com/store/images/product/500/MON1187707.JPG","https://mms.mckesson.com/assets/img/footer-bg-ele.svg","No","","","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://mms.mckesson.com/product/1187710/McKesson-Brand-87-320",0.0625,1339,"https://cf1.bettymills.com/store/images/product/500/MON1187707.JPG","https://imgcdn.mckesson.com/CumulusWeb/Images/High_Res/1187710_ppkgleft.jpg","Yes","McKesson","87-320","",""
"https://www.bettymills.com/mckesson-ecg-snap-electrode-monitoring-non-radiolucent-50-per-pack-87-50sg-mon1187707pk","McKesson ECG Snap Electrode, Monitoring Non-Radiolucent - McKesson 87-50SG PK - Betty Mills","organic","https://www.wholesalepoint.com/product/McKesson-87-50SG-PK.aspx?srsltid=AfmBOooTase3EABmxeMIIFPhLclMbdLlIVowpJ4asQfnpHerwv7TFTIt","N/A",6297,"https://cf1.bettymills.com/store/images/product/500/MON1187707.JPG","https://www.wholesalepoint.com/mm5/","No","","","",""
"https://www.bettymills.com/guardian-helmets-autism-epilepsy-seizure-helmet-gh-4-02-gdhgh-4-02","Guardian Helmets Autism, Epilepsy & Seizure Helmet - Guardian Helmets GH-4-02 EA - Betty Mills","organic","https://archive.org/stream/NEW_1/NEW.txt&ld=20140121&ap=2&app=","N/A",327316,"https://cf1.bettymills.com/store/images/product/500/GDHGH-4-00.JPG","https://athena.archive.org/0.gif?kind=track_js&track_js_case=control&cache_bust=1200345741","No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - Betty Mills","organic","https://www.avantorsciences.com/us/en/category/27703728/formalin",0,1,"https://cf1.bettymills.com/store/images/product/500/MON887505EA.JPG","https://digitalassets.avantorsciences.com/adaptivemedia/rendition?id=aad6bcccd75291201cb98df0ebf19f38d8b6e2d8&vid=c349f7513dd84533adee23ad4c3fb41e2df6ad10&prid=web&clid=SAPDAM","No","","","",""
"https://www.bettymills.com/ek-industries-histology-reagent-neutral-phosphate-buffered-formalin-fixative-10-percent-1-gal-4499-gal-mon887505ea","Histology Reagent Neutral Phosphate Buffered Formalin Fixative 10% 1 gal. - EK Industries 4499-GAL EA - Betty Mills","organic","https://www.weberscientific.com/weber-scientific-formalin-10-neutral-buffered-solution?srsltid=AfmBOophQwg_Co5sEtw3WXIFS4phEHufVopfwSFiBON4NfhGyh1zmx1y",0.25,2383,"https://cf1.bettymills.com/store/images/product/500/MON887505EA.JPG","https://d163axztg8am2h.cloudfront.net/static/img/ca/18/6a60fc70047b8a8c77b25f57ad3a.webp","Yes","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.shopprudentialuniforms.com/men-39-s-industrial-color-block-short-45-sleeve-shirt/2727938/p","N/A",3868,"https://cf1.bettymills.com/store/images/product/500/VFI24BKER.JPG","https://test10.azureedge.net/images/42826/siteseal_gd_3_h_d_m.gif","No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.usaworkuniforms.com/products/dickies-s-s-industrial-color-block-shirt-24?srsltid=AfmBOoqrtbEIakFDdV5xizt51LHZpIXx3wSahpW6PH-yoIId9CUCOO1o",0.671875,11727,"https://cf1.bettymills.com/store/images/product/500/VFI24BKER.JPG","http://www.usaworkuniforms.com/cdn/shop/products/24BKCH_800x.jpg?v=1748853577","No","","","",""
"https://www.bettymills.com/dickies-mens-industrial-color-block-short-sleeve-shirt-24bker-rg-3xl-vfi24bker-rg-3xl","Dickies Men's Industrial Color Block Short-Sleeve Shirt - Dickies 24BKER-RG-3XL EA - Betty Mills","organic","https://www.classiccustomuniforms.com/men-39-s-industrial-color-block-short-45-sleeve-shirt/2727938/p","N/A",2504,"https://cf1.bettymills.com/store/images/product/500/VFI24BKER.JPG","https://verify.authorize.net/anetseal/images/secure90x72.gif","Yes","","","",""
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://www.rehabmart.com/product/nellcor-oxisensor-ii-oxygen-transducer-29770.html?srsltid=AfmBOoofibmpOvR0395AkVoXdl0aCkiXDQOgmK0GagfpeNDb0OC59gM_","N/A",2277,"https://cf1.bettymills.com/store/images/product/500/MON447812.JPG","https://image.rehabmart.com/include-mt/img-resize.asp?output=webp&path=/imagesfromrd/2017-06-30_13-31-40.jpg&newwidth=740&quality=80","Yes","McKesson","","","40.38"
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://www.blowoutmedical.com/oximax-max-n-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOorGzl3dfTcH3DKQ8-bc3sgcHxW_yyIQfb_fA7N3iNlZE818SRUD",0,6330,"https://cf1.bettymills.com/store/images/product/500/MON447812.JPG","https://www.blowoutmedical.com/media/catalog/product/cache/4257d56322b92cd1475d45390f3d75e4/n/p/npbmaxn.png","Yes","Mallinckrodt","","",697.71
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://www.vitalitymedical.com/oximax-neonatal-adult-oxygen-sensor.html?srsltid=AfmBOoo20Y8Alp3BwWPPt2eJdsvbEgwac008ptX8r0LM_RjUXgyWz9rw",0,21101,"https://cf1.bettymills.com/store/images/product/500/MON447812.JPG","https://www.vitalitymedical.com/media/catalog/product/cache/de6c645b4ba0a0945c43c821ae2a0ac4/m/a/max-n.png","Yes","Mallinckrodt","","",22.25
"https://www.bettymills.com/oximax-pulse-oximeter-sensor-oximax-neonatal-adult-maxn-mon447812ea","OxiMax Pulse Oximeter Sensor OxiMax Neonatal / Adult - Cardinal Health MAXN EA - Betty Mills","organic","https://honestmed.com/shop/Medical-Facility/Diagnostic-Instruments-Equipment/Oximeters/M114669?srsltid=AfmBOopnE1GQVbxJiJfPb0fjF95LuUnhOcOyLBM7ptYcvIZdbdDZfXWr",0,4235,"https://cf1.bettymills.com/store/images/product/500/MON447812.JPG","https://d3qbod4c9309eq.cloudfront.net/assets/images/instagram.webp","Yes","","","",""
```





### File: src/routes/compare.js

```javascript
const express = require('express');

const router = express.Router();
const { readCSV, validateURL } = require('../utils/csvReader');
const { scrapeBaseProduct } = require('../utils/baseScraper');
const fetchSerpResults = require('../utils/serpFetcher');
const scrapeCompetitor = require('../utils/competitorScraper');
const { compareImages } = require('../utils/imageComparator');
const { readPublicSheet } = require('../utils/publicSheetReader');
const { extractLdAttributes } = require('../utils/jsonLdParser');
const { generateCSV, createOutputData } = require('../utils/csvGenerator');

router.post('/compare', async (req, res) => {
    try {
        console.log('[INIT] Received compare request');
        const globalStart = Date.now();
        let urls = [];
        const { type } = req.body;
        console.log(`[INFO] Input type: ${type}`);

        switch (type) {
            case 'sheet':
                if (!req.body.sheetId) return res.status(400).json({ error: 'Sheet ID required for sheet type' });
                console.log(`[STEP] Reading from Google Sheet (sheetId: ${req.body.sheetId}, gid: ${req.body.gid || 0})`);
                urls = await readPublicSheet(req.body.sheetId, req.body.gid || 0);
                break;

            case 'csv':
                if (!req.body.csvPath) return res.status(400).json({ error: 'CSV path required for CSV type' });
                console.log(`[STEP] Reading from CSV at path: ${req.body.csvPath}`);
                urls = await readCSV(req.body.csvPath);
                break;

            case 'url':
                if (!req.body.url) return res.status(400).json({ error: 'URL required for URL type' });
                console.log(`[STEP] Received direct URLs`);
                urls = Array.isArray(req.body.url) ? req.body.url : [req.body.url];
                break;

            default:
                return res.status(400).json({ error: 'Invalid type specified. Use "sheet", "csv", or "url"' });
        }

        console.log(`[INFO] Total URLs fetched: ${urls.length}`);
        const validUrls = urls.filter(url => {
            const isValid = validateURL(url);
            if (!isValid) console.warn(`[WARN] Invalid URL skipped: ${url}`);
            return isValid;
        });

        console.log(`[INFO] Valid URLs to process: ${validUrls.length}`);
        if (validUrls.length === 0) return res.status(400).json({ error: 'No valid URLs provided' });

        const allResults = [];
        const concurrencyLimit = 10;
        const batches = [];

        for (let i = 0; i < validUrls.length; i += concurrencyLimit) {
            batches.push(validUrls.slice(i, i + concurrencyLimit));
        }

        console.log(`[STEP] Starting batch processing: ${batches.length} batches`);

        for (const [batchIndex, batch] of batches.entries()) {
            console.log(`[BATCH ${batchIndex + 1}] Processing batch of ${batch.length} URLs`);
            const batchResults = await Promise.all(
                batch.map(async (url) => {
                    const urlStart = Date.now();
                    try {
                        console.log(`[URL] Processing base URL: ${url}`);
                        const baseStart = Date.now();
                        const baseProduct = await scrapeBaseProduct(url);

                        const baseTime = (Date.now() - baseStart) / 1000;
                        console.log(`[TIME] Base scrape for ${url} took ${baseTime}s`);
                        if (!baseProduct) {
                            console.warn(`[WARN] Failed to scrape base product: ${url}`);
                            return null;
                        }

                        console.log(`[SCRAPE] Base product scraped: ${baseProduct.name || baseProduct.searchTerm}`);
                        const excludeDomain = new URL(url).hostname;

                        const serpStart = Date.now();
                        const serpResults = await fetchSerpResults(baseProduct.searchTerm, excludeDomain);
                        const serpTime = (Date.now() - serpStart) / 1000;
                        console.log(`[TIME] SERP fetch for ${url} took ${serpTime}s`);

                        if (!serpResults || serpResults.length === 0) {
                            console.warn(`[WARN] No SERP results for: ${url}`);
                            return null;
                        }
                        console.log(`[SERP] ${serpResults.length} competitor URLs found for: ${url}`);


                        const competitors = await Promise.all(
                            serpResults.map(async (result) => {
                                try {
                                    console.log(`[COMP] Scraping competitor: ${result.url}`);
                                    const compData = await scrapeCompetitor(result.url);
                                    if (!compData || !compData.compImage) {
                                        console.warn(`[WARN] No competitor image for: ${result.url}`);
                                        return null;
                                    }

                                    const similarityScore = await compareImages(baseProduct.image, compData.compImage);
                                    const attributes = extractLdAttributes(compData.jsonLd);

                                    return { ...result, ...compData, attributes, similarityScore };
                                } catch (error) {
                                    console.error(`[ERROR] Competitor scrape failed: ${result.url}`, error.message);
                                    return null;
                                }
                            })
                        );


                        const urlTime = (Date.now() - urlStart) / 1000;
                        console.log(`[TIME] Total time for ${url} took ${urlTime}s`);

                        return { baseProduct, competitors };
                    } catch (error) {
                        console.error(`[ERROR] Failed processing URL: ${url}`, error.message);
                        return null;
                    }
                })
            );

            allResults.push(...batchResults.filter(Boolean));
            console.log(`[BATCH ${batchIndex + 1}] Completed`);
        }

        console.log('[STEP] Generating output CSV');
        const outputData = allResults.flatMap(result =>
            result ? createOutputData(result.baseProduct, result.competitors) : []
        );

        if (outputData.length === 0) {
            console.warn('[WARN] No valid output data generated');
            return res.status(404).json({ error: 'No valid results generated' });
        }

        const csvPath = generateCSV(outputData, `results_${Date.now()}.csv`);
        console.log(`[DONE] CSV file created: ${csvPath}`);

        console.log(`[TOTAL TIME] All URLs processed in ${(Date.now() - globalStart) / 1000}s`);

        res.download(csvPath, (err) => {
            if (err) console.error('[ERROR] Download failed:', err);
        });

    } catch (error) {
        console.error('[ERROR] Internal server error:', error);
        res.status(500).json({
            error: error.message,
            stack: process.env.NODE_ENV === 'development' ? error.stack : undefined
        });
    }
});

module.exports = router;

```





### File: src/utils/attributeExtractor.js

```javascript
//
// Add to src/utils/attributeExtractor.js
const extractUniversalAttributes = ($) => {
    const attrs = {};

    // Price extraction from common patterns
    const priceSelectors = [
        '[itemprop="price"]',
        '.price',
        '.product-price',
        '[data-price]'
    ];

    priceSelectors.some(sel => {
        const priceText = $(sel).first().text();
        const priceMatch = priceText.match(/\$?(\d+\.\d{2})/);
        if (priceMatch) attrs.price = priceMatch[1];
        return !!priceMatch;
    });

    // Brand extraction
    const brandSelectors = [
        '[itemprop="brand"]',
        '[data-brand]',
        '.product-brand'
    ];

    brandSelectors.some(sel => {
        const brand = $(sel).first().text().trim();
        if (brand) attrs.brand = brand;
        return !!brand;
    });

    return attrs;
};

```





### File: src/utils/baseScraper.js

```javascript
const puppeteer = require('puppeteer');

let browser;

const getBrowser = async () => {
    if (!browser) {
        browser = await puppeteer.launch({ headless: true });
    }
    return browser;
};

const scrapeBaseProduct = async (url) => {
    const browser = await getBrowser();
    const page = await browser.newPage();
    await page.setUserAgent(process.env.USER_AGENT);
    await page.goto(url, { waitUntil: 'domcontentloaded' });

    const image = await page.$eval('a.product-image.col-xs-12 img', img => img.src).catch(() => '');
    const title = await page.title();
    const metaDescription = await page.$eval('meta[name="description"]', el => el.content).catch(() => '');
    const metaKeywords = await page.$eval('meta[name="keywords"]', el => el.content).catch(() => '');

    await page.close();

    return {
        url,
        title,
        metaDescription,
        metaKeywords,
        image,
        searchTerm: title,
        name: title
    };
};

const closeBrowser = async () => {
    if (browser) {
        await browser.close();
        browser = null;
    }
};

module.exports = { scrapeBaseProduct, closeBrowser };

```





### File: src/utils/batchProcessor.js

```javascript
// Add to src/controllers/batchProcessor.js
const processBatch = async (urls, batchSize = 5) => {
    const results = [];
    const limiter = new Bottleneck({
        maxConcurrent: batchSize,
        minTime: 1000 // Rate limiting
    });

    await Promise.all(urls.map(url =>
        limiter.schedule(async () => {
            try {
                const baseProduct = await scrapeBaseProduct(url);
                const serpResults = await fetchSerpResults(baseProduct.searchTerm);

                const competitors = await Promise.all(
                    serpResults.map(result =>
                        scrapeCompetitor(result.url)
                            .then(compData => ({
                                ...result,
                                ...compData,
                                similarity: calculateSimilarity(baseProduct, compData)
                            }))
                    )
                );

                results.push({
                    baseProduct,
                    competitors: competitors.sort((a, b) => b.similarity - a.similarity)
                });
            } catch (error) {
                console.error(`Failed processing ${url}:`, error);
            }
        })
    );

    return results;
};

```





### File: src/utils/competitorScraper.js

```javascript
const axios = require('axios');
const cheerio = require('cheerio');
const puppeteer = require('puppeteer');
const { extractJsonLd } = require('./jsonLdParser');

// Retry wrapper for network calls
const scrapeWithRetry = async (url, retries = 3, delayMs = 2000) => {
    for (let i = 0; i < retries; i++) {
        try {
            const response = await axios.get(url, {
                timeout: 15000,
                maxRedirects: 5,
                headers: {
                    'User-Agent': 'Mozilla/5.0',
                }
            });
            return response;
        } catch (e) {
            if (i === retries - 1) throw e;
            await new Promise(r => setTimeout(r, delayMs * (i + 1)));
        }
    }
};

// Image validity filter
const isImageValid = (src) => {
    if (!src) return false;
    const lower = src.toLowerCase();
    return !lower.endsWith('.svg') &&
        !lower.includes('logo') &&
        !lower.includes('icon') &&
        !lower.includes('banner') &&
        !lower.includes('placeholder') &&
        !lower.startsWith('data:image'); // skip base64 inline
};

// Parse size from attributes or inline style
const parseSize = (el, $) => {
    let w = parseInt($(el).attr('width')) || 0;
    let h = parseInt($(el).attr('height')) || 0;

    const style = $(el).attr('style');
    if (style) {
        const wMatch = style.match(/width\s*:\s*(\d+)px/i);
        const hMatch = style.match(/height\s*:\s*(\d+)px/i);
        if (wMatch) w = parseInt(wMatch[1]);
        if (hMatch) h = parseInt(hMatch[1]);
    }

    return w * h;
};

// Context boost if inside product/main sections
const isProductContext = (el, $) => {
    return $(el).parents('div[class*=product], section[class*=product], main, #content, .product-main, .product-image').length > 0;
};

// Recursively find product image in any JSON-LD structure
const findProductImageFromJsonLd = (data) => {
    if (!data) return null;
    if (Array.isArray(data)) {
        for (const item of data) {
            const img = findProductImageFromJsonLd(item);
            if (img) return img;
        }
    }
    if (typeof data === 'object') {
        if (data['@type'] && data['@type'].toLowerCase() === 'product' && data.image) {
            return Array.isArray(data.image) ? data.image[0] : data.image;
        }
        if (data['@graph']) return findProductImageFromJsonLd(data['@graph']);
    }
    return null;
};

// Get image src from element, supporting lazy-load & srcset
const getImageSrc = (el, $, baseUrl) => {
    let src = $(el).attr('src') ||
        $(el).attr('data-src') ||
        $(el).attr('data-lazy') ||
        $(el).attr('data-original') ||
        null;

    if (!src && $(el).attr('srcset')) {
        // Get largest image in srcset
        const parts = $(el).attr('srcset').split(',').map(s => s.trim().split(' ')[0]);
        src = parts[parts.length - 1];
    }

    if (!src) return null;

    try {
        return new URL(src, baseUrl).href;
    } catch {
        return null;
    }
};

// Main scrape function
const scrapeCompetitor = async (url) => {
    try {
        const response = await scrapeWithRetry(url);
        const $ = cheerio.load(response.data);

        const metaTitle = $('title').text().trim();
        const metaDescription = $('meta[name="description"]').attr('content') || '';
        const bodyText = $('body').text().replace(/\s+/g, ' ').trim();
        const wordCount = bodyText.split(/\s+/).length;
        const jsonLdRaw = extractJsonLd(response.data);

        const candidates = [];

        // Layer 1: og:image
        const ogImage = $('meta[property="og:image"]').attr('content');
        if (ogImage && isImageValid(ogImage)) {
            candidates.push({
                src: new URL(ogImage, url).href,
                score: 1000
            });
        }

        // Layer 2: JSON-LD Product
        const jsonLdImage = findProductImageFromJsonLd(jsonLdRaw);
        if (jsonLdImage && isImageValid(jsonLdImage)) {
            candidates.push({
                src: new URL(jsonLdImage, url).href,
                score: 950
            });
        }

        // Layer 3: All <img> tags with scoring
        $('img').each((_, el) => {
            const src = getImageSrc(el, $, url);
            if (!isImageValid(src)) return;

            const size = parseSize(el, $);
            if (size < 2000) return; // skip very small images

            const contextBoost = isProductContext(el, $) ? 200 : 0;
            candidates.push({
                src,
                score: size + contextBoost
            });
        });

        // Deduplicate by src
        const unique = {};
        for (const c of candidates) {
            if (!unique[c.src] || unique[c.src].score < c.score) {
                unique[c.src] = c;
            }
        }
        let sorted = Object.values(unique).sort((a, b) => b.score - a.score);

        // Layer 4: Puppeteer fallback if no candidates
        let compImage = sorted.length > 0 ? sorted[0].src : null;
        if (!compImage) {
            const browser = await puppeteer.launch({ headless: 'new', args: ['--no-sandbox'] });
            const page = await browser.newPage();
            await page.setUserAgent('Mozilla/5.0');
            await page.goto(url, { waitUntil: 'networkidle2', timeout: 20000 });

            // Try og:image dynamically
            const dynamicOg = await page.$eval('meta[property="og:image"]', el => el?.content || null).catch(() => null);
            if (dynamicOg && isImageValid(dynamicOg)) {
                compImage = new URL(dynamicOg, url).href;
            } else {
                // Grab largest visible image
                const imgs = await page.$$eval('img', els => els.map(el => {
                    const rect = el.getBoundingClientRect();
                    return {
                        src: el.src || el.dataset.src || null,
                        area: rect.width * rect.height
                    };
                }));
                const biggest = imgs.filter(i => i.src && !i.src.includes('logo') && !i.src.includes('icon'))
                    .sort((a, b) => b.area - a.area)[0];
                if (biggest) compImage = biggest.src;
            }

            await browser.close();
        }

        return {
            url,
            metaTitle,
            metaDescription,
            wordCount,
            compImage,
            jsonLd: jsonLdRaw,
            rawHTML: response.data
        };
    } catch (error) {
        console.error(`Scraping failed for ${url}: ${error.message}`);
        return null;
    }
};

module.exports = scrapeCompetitor;

```





### File: src/utils/csvGenerator.js

```javascript
const { Parser } = require('json2csv');
const fs = require('fs');
const path = require('path');

const generateCSV = (data, filename = 'output.csv') => {
    try {
        const outputDir = path.join(__dirname, '../output');
        if (!fs.existsSync(outputDir)) fs.mkdirSync(outputDir);

        const filePath = path.join(outputDir, filename);
        const parser = new Parser();
        const csv = parser.parse(data);

        fs.writeFileSync(filePath, csv);
        return filePath;
    } catch (error) {
        throw new Error(`CSV generation failed: ${error.message}`);
    }
};

const createOutputData = (baseProduct, competitors) => {
    return competitors
        .filter(Boolean) // remove null/undefined competitors
        .map(comp => ({
            base_url: baseProduct?.url || '',
            search_term: baseProduct?.searchTerm || '',
            result_type: comp?.type || '',
            competitor_url: comp?.url || '',
            similarity_score: comp?.similarityScore ?? 'N/A',
            word_count: comp?.wordCount ?? '',
            prodImage: baseProduct?.image || '',
            compImage: comp?.compImage || '',
            json_ld_found: Array.isArray(comp?.jsonLd) && comp.jsonLd.length > 0 ? 'Yes' : 'No',
            brand: comp?.attributes?.brand || '',
            model: comp?.attributes?.model || '',
            gtin: comp?.attributes?.gtin || '',
            price: comp?.attributes?.price || ''
        }));
};

module.exports = { generateCSV, createOutputData };

```





### File: src/utils/csvReader.js

```javascript
const csv = require('csv-parser');
const fs = require('fs');

const readCSV = (filePath) => {
    return new Promise((resolve, reject) => {
        const urls = [];
        fs.createReadStream(filePath)
            .pipe(csv())
            .on('data', (row) => urls.push(row.url))
            .on('end', () => resolve(urls))
            .on('error', reject);
    });
};

const validateURL = (url) => {
    try {
        new URL(url);
        return true;
    } catch {
        return false;
    }
};

module.exports = { readCSV, validateURL };

```





### File: src/utils/gtinValidator.js

```javascript
// Add to src/utils/gtinValidator.js
const validateGTIN = (gtin) => {
    if (!/^\d+$/.test(gtin)) return false;

    const digits = gtin.split('').map(Number);
    const checkDigit = digits.pop();

    let sum = 0;
    digits.forEach((d, i) => {
        sum += d * (i % 2 === 0 ? 3 : 1);
    });

    const calculatedCheck = (10 - (sum % 10)) % 10;
    return checkDigit === calculatedCheck;
};

```





### File: src/utils/imageComparator.js

```javascript
const { imageHash } = require('image-hash');
const { promisify } = require('util');
const hashImage = promisify(imageHash);
const hamming = require('hamming-distance');

const compareImages = async (baseImageUrl, compImageUrl) => {
    if (!baseImageUrl || !compImageUrl) {
        console.warn('Missing image URLs for comparison');
        return null;
    }

    try {
        console.log(`Comparing base image: ${baseImageUrl} with: ${compImageUrl}`);

        // Hash both images in parallel for speed
        const [baseHash, compHash] = await Promise.all([
            hashImage(baseImageUrl, 16, true),
            hashImage(compImageUrl, 16, true)
        ]);

        // Ensure both hashes are strings of same length
        if (!baseHash || !compHash || baseHash.length !== compHash.length) {
            console.warn(`Invalid hash generated for: ${compImageUrl}`);
            return null;
        }

        // Compute similarity
        const similarity = 1 - (hamming(baseHash, compHash) / baseHash.length);

        // Clamp to 0–1 to prevent negative or >1 values
        const safeSimilarity = Math.max(0, Math.min(1, similarity));

        console.log(`Similarity score: ${safeSimilarity}`);
        return safeSimilarity;
    } catch (err) {
        console.error(`Image comparison failed: ${err.message}`);
        return null;
    }
};

module.exports = { compareImages };

```





### File: src/utils/jsonLdParser.js

```javascript
const cheerio = require('cheerio');

const extractJsonLd = (html) => {
    const $ = cheerio.load(html);
    const ldScripts = $('script[type="application/ld+json"]');
    const jsonLd = [];

    ldScripts.each((i, el) => {
        try {
            const content = $(el).html();
            const parsed = JSON.parse(content);
            jsonLd.push(parsed);
        } catch (e) {
            // Skip invalid JSON
        }
    });

    return jsonLd;
};

// In src/utils/jsonLdParser.js
const extractLdAttributes = (jsonLd) => {
    const attributes = { brand: '', model: '', gtin: '', price: '' };

    jsonLd.forEach(ld => {
        try {
            if (ld['@type'] === 'Product' || ld['@type']?.includes('Product')) {
                attributes.brand = ld.brand?.name || ld.brand || attributes.brand;
                attributes.model = ld.model || attributes.model;
                attributes.gtin = ld.gtin || attributes.gtin;
                attributes.price = ld.offers?.price ||
                    ld.offers?.[0]?.price ||
                    ld.price ||
                    attributes.price;
            }
        } catch (e) {
            console.error('JSON-LD parse error:', e);
        }
    });

    return attributes;
};
// Enhance src/utils/jsonLdParser.js
const parseProductSchema = (jsonLd) => {
    const product = jsonLd.find(item =>
        item['@type'] === 'Product' ||
        (Array.isArray(item['@type']) && item['@type'].includes('Product'))
    );

    if (!product) return null;

    return {
        gtin: product.gtin13 || product.gtin12 || product.gtin14 || product.gtin8,
        brand: product.brand?.name || product.brand,
        model: product.model || product.sku,
        price: product.offers?.price || product.offers?.[0]?.price,
        image: product.image?.url || product.image
    };
};
module.exports = { extractJsonLd, extractLdAttributes, parseProductSchema };

```





### File: src/utils/productMatcher.js

```javascript
// Add to src/utils/productMatcher.js
const calculateSimilarity = (baseProduct, competitor) => {
    // Weighted scoring (adjust weights as needed)
    const weights = {
        title: 0.4,
        brand: 0.2,
        model: 0.15,
        gtin: 0.15,
        price: 0.1
    };

    let score = 0;

    // Title similarity (Levenshtein distance)
    score += stringSimilarity.compareTwoStrings(
        baseProduct.title.toLowerCase(),
        competitor.metaTitle.toLowerCase()
    ) * weights.title;

    // Exact match bonuses
    if (baseProduct.brand && competitor.attributes.brand) {
        score += (baseProduct.brand === competitor.attributes.brand) ? weights.brand : 0;
    }

    if (baseProduct.model && competitor.attributes.model) {
        score += (baseProduct.model === competitor.attributes.model) ? weights.model : 0;
    }

    if (baseProduct.gtin && competitor.attributes.gtin) {
        score += (baseProduct.gtin === competitor.attributes.gtin) ? weights.gtin : 0;
    }

    return Math.min(Math.round(score * 100), 100); // Cap at 100
};

```





### File: src/utils/publicSheetReader.js

```javascript
const axios = require('axios');
const csv = require('csv-parser');
const { Readable } = require('stream');

async function readPublicSheet(sheetId, gid = 0) {
    const csvUrl = `https://docs.google.com/spreadsheets/d/${sheetId}/export?format=csv&gid=${gid}`;

    try {
        const response = await axios.get(csvUrl, {
            responseType: 'stream'
        });

        return new Promise((resolve, reject) => {
            const results = [];
            const stream = Readable.from(response.data)
                .pipe(csv())
                .on('data', (row) => results.push(row.URL)) // Assuming column is named "URL"
                .on('end', () => resolve(results))
                .on('error', reject);
        });
    } catch (error) {
        console.error('Error reading public sheet:', error.message);
        throw error;
    }
}

module.exports = { readPublicSheet };

```





### File: src/utils/serpFetcher.js

```javascript
require('dotenv').config();

const axios = require('axios');

const fetchSerpResults = async (query, excludeDomain) => {
    const data = JSON.stringify({ q: query });

    const config = {
        method: 'post',
        maxBodyLength: Infinity,
        url: 'https://google.serper.dev/search',
        headers: {
            'X-API-KEY': process.env.SERP_API_KEY,
            'Content-Type': 'application/json'
        },
        data
    };

    try {
        const response = await axios.request(config);
        const result = response.data;

        const organicLimit = parseInt(process.env.ORGANIC_LIMIT || 5);
        const shoppingLimit = parseInt(process.env.SHOPPING_LIMIT || 3);

        const organicResults = (result.organic || [])
            .filter(r => !r.link.includes(excludeDomain))
            .slice(0, organicLimit)
            .map(r => ({
                type: 'organic',
                url: r.link,
                title: r.title,
                snippet: r.snippet
            }));

        const shoppingResults = (result.shopping || [])
            .slice(0, shoppingLimit)
            .map(r => ({
                type: 'shopping',
                url: r.link,
                title: r.title,
                price: r.price
            }));

        return [...organicResults, ...shoppingResults];
    } catch (err) {
        console.error('Serper fetch error:', err.message);
        return [];
    }
};

module.exports = fetchSerpResults;

```




