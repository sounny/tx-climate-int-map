# Texas Climate, Extreme Weather & Vulnerability Mapper

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-brightgreen?style=for-the-badge&logo=github)](https://sounny.github.io/tx-climate-int-map/)
[![Course](https://img.shields.io/badge/Course-GEOG_331_Texas_Geography-maroon?style=for-the-badge)](https://sounny.github.io/tx-climate-int-map/)

An interactive, browser-native Leaflet.js spatial learning application for geography students to map, annotate, and analyze extreme meteorological events and vulnerable urban infrastructure across the State of Texas.

---

## 🌟 Live Web Application

Access the live tool directly on GitHub Pages:  
👉 **[https://sounny.github.io/tx-climate-int-map/](https://sounny.github.io/tx-climate-int-map/)**

---

## 🗺️ Key Features

* **Texas-Centered Multi-Layer Basemap (100% Free, Zero API Key Required):**
  * ESRI Dark Gray Canvas (High-contrast cartographic base + reference labels)
  * ESRI World Imagery (High-Resolution Satellite + Boundaries & Places)
  * ESRI World Topographic Map
  * ESRI Light Gray Canvas
  * OpenStreetMap
  * Texas Urban Triangle and regional anchor cities (Houston, Dallas-Fort Worth, San Antonio, Austin, Corpus Christi, El Paso, Beaumont, Brownsville, Lubbock).

* **Historical Extreme Weather Event Presets:**
  * 🌀 **Hurricane Harvey (2017):** Category 4 landfall at Rockport, 4-day meteorological stall, 60+ inches of rainfall, Addicks/Barker reservoir releases, Houston Ship Channel petrochemical risks.
  * ❄️ **Winter Storm Uri (Feb 2021):** Statewide Arctic polar plunge, ERCOT power generation trip nodes, Permian Basin wellhead freeze-offs, municipal water pressure loss centers.
  * 🌊 **Hurricane Ike (2008):** Bolivar Peninsula 17-ft storm surge washover, Galveston Seawall overtopping, CenterPoint metropolitan blackout swath.
  * ✏️ **Blank Texas Canvas:** Draw and annotate custom historical events from scratch (e.g., 1900 Galveston Storm, Allison 2001, Texas 2011 Drought, Halloween 2015 Floods).

* **Cartographic Annotation & Drawing Toolkit:**
  * **Storm Track & Freeze Front Vector Drawer:** Multi-point polyline tool with category markers and dashed Arctic front styling.
  * **Vulnerability Markers:**
    * ⚡ ERCOT Power Grid / Generation Outage
    * 💧 Bayou / Reservoir / Water Treatment Facility
    * 🏭 Petrochemical Refinery / Industrial Toxic Risk
    * 🏥 Hospital / Emergency Operations Center / Shelter
    * 🛣️ Flooded Evacuation Highway / Cut-off Route (I-10, US-59, I-45)
    * 🌀 Storm Eye / Landfall Coordinate
    * 🏘️ Social Vulnerability / Environmental Justice Community
    * ⚠️ Hazard / Contamination Point
  * **Custom Text Callouts:** Drop draggable, styled label boxes anywhere on the map.

* **1-Click High-Resolution Submission PNG Export:**
  * Uses client-side `html2canvas` rasterization.
  * Captures the live Leaflet map canvas, vector tracks, custom markers, labels, dynamic cartographic title block (Student Name, Event Title, Date, Course), and color-coded map legend into a crisp `Texas_Climate_Vulnerability_Map_[Student_Name].png`.

* **Integrated Spatial Synthesis Assistant:**
  * Built-in structured text drafting area aligned to the 3-part evaluation rubric (Spatial Pathway, Critical Infrastructure, Social Vulnerability).
  * 1-Click **"Copy Text"** button to paste directly into Canvas submission boxes.

---

## 💻 Embedding in Canvas LMS

To embed this interactive mapper directly inside a Canvas Assignment or Wiki Page, paste the following HTML snippet in the Canvas Rich Content Editor (via HTML view):

```html
<div style="max-width: 1000px; margin: 0 auto; border-radius: 12px; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,0.15);">
  <iframe 
    src="https://sounny.github.io/tx-climate-int-map/" 
    width="100%" 
    height="720" 
    style="border: none; display: block;" 
    allow="fullscreen" 
    title="Texas Climate & Extreme Weather Vulnerability Mapper">
  </iframe>
</div>
```

---

## 🏛️ Academic Attribution & Course Context

* **Course:** GEOG 331 (Geography of Texas)
* **Institution:** Department of History & Geography, Texas Southern University
* **Instructor:** Dr. Moulay Anwar Sounny-Slitine
