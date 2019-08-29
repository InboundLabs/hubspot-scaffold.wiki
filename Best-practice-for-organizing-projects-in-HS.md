The way a project is organized is important to ensure a better understanding of the project among various developers.
Therefore we suggest that it be obtained by using the following structure


### HubSpot File Structure
```console
.. Hubspot::
.
├── Custom
├── Marketplace
...
├──[Project Name ( Website, Landing Page...)]
    └── Modules
    │   └── [ Module Name].html
    ├── Templates
    │   └── [Project Name] - [Template Name]
    ├── Partials
    |   └── [ Partial Name].html
    ├── System Pages
    |   ├── Error Pages
    |   ├── Password Pages
    |   ├── Search Results Pages
    |   └── Subscription Pages
    ├── Assets
        ├── [Project Name] - General.css
        └── [Project Name] - General.js
```