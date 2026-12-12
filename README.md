# Awesome Apps

An opinionated list of awesome [OpenCloud](https://github.com/opencloud-eu/opencloud) apps, extensions, services and other resources.

## Attention please!

> :warning: While we are proud to present you these resources, we can't give any guarantees that they will work for you or that they will be stable. Feel free to open issues in the respective, linked repositories or contribute to the projects in any other way.

If you'd like to contribute to this list, please feel free to make a pull request.

## Table of Contents

- [Build your own](#build-your-own)
- [Viewers & Editors](#viewers--editors)
- [File Actions](#file-actions)
- [File Sidebar Panels](#file-sidebar-panels)
- [Global Progress Bars](#global-progress-bars)

---

## OpenCloud Apps and Extensions

Please follow the steps provided in our [documentation](https://docs.opencloud.eu/docs/admin/configuration/web-applications) if you want to install any of the
following apps and extensions. For some of them there are released artifacts, others still need to be built from source code.

### Build your own

If you want to build your own apps and extensions, the place to start is our [app boilerplate](https://github.com/opencloud-eu/web-app-skeleton).
Reach out to us if you need any help. And don't forget to add your apps and extensions to this document. :-)

### Viewers & Editors

- [Office Home](https://github.com/phillip9933/opencloud-office-home) - Find and create documents, spreadsheets, presentations and drawings using OpenCloud’s configured editor
- [Document Workflow](https://github.com/phillip9933/opencloud-document-workflow) - PDF Inbox, OCR, review and automatic filing; companion service required (community beta)
- [Draw.io](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-draw-io) - View and edit [draw.io](https://www.draw.io) diagrams
- [Excalidraw Whiteboard](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-excalidraw) - Collaborative [Excalidraw](https://excalidraw.com) whiteboards with real-time editing
- [Apollon](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-apollon) - Collaborative UML diagrams with the [Apollon](https://github.com/ls1intum/Apollon) editor
- [Excalidraw](https://github.com/mschneider82/opencloud-excalidraw) - View and edit [excalidraw.com](https://excalidraw.com) diagrams
- [EPub Reader](https://github.com/opencloud-eu/web/tree/main/packages/web-app-epub-reader) - Read eBooks in .epub format using [epub.js](https://github.com/futurepress/epub.js)
- [OpenCloud Comic Reader](https://github.com/GaijinSystems/opencloud-comicreader) - Read CBZ, CBR and CB7 comics, password-protected ones included
- [PDF Viewer](https://github.com/opencloud-eu/web/tree/main/packages/web-app-pdf-viewer) - Read PDFs utilizing native browser pdf rendering
- [Preview](https://github.com/opencloud-eu/web/tree/main/packages/web-app-preview) - View images, watch videos and listen to audio files
- [RAW Viewer](https://github.com/nikof7/opencloud-raw-viewer) - View camera RAW photos (Sony ARW, Canon CR2/CR3, Nikon NEF, DNG and more) with the preview the server renders
- [Text Editor](https://github.com/opencloud-eu/web/tree/main/packages/web-app-text-editor) - Edit markdown and plain text file types using [MD Editor v3](https://github.com/imzbf/md-editor-v3)
- [Maps](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-maps) - Open .gpx files and see location data of geotagged images in the sidebar
- [Arcade](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-arcade) - Open and play .nes ROMs in your browser
- [3D Model Viewer](https://github.com/LetsDrinkSomeTea/opencloud-3dviewer) - Open 3D models in your browser using [three.js](https://threejs.org/)
- [Presentation Viewer](https://github.com/JankariTech/web-app-presentation-viewer) - View markdown presentation slides in your browser using [reveal.js](https://revealjs.com/)
- [BPMN Editor](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-bpmn) - Create, view and edit BPMN diagrams
- [OpenCloud Forms](https://github.com/JulesMellot/opencloud-forms) - Create and share forms, collect responses and file uploads, and export results to spreadsheets. Requires the companion Forms server.
- [News](https://github.com/gnacho/ocnews) - Read RSS/Atom feeds inside OpenCloud; multi-user, compatible with the Nextcloud News API. Requires the companion ocapps server.
- [Notes](https://github.com/gnacho/ocnotes) - Markdown notes with categories and favorites; multi-user, compatible with the Nextcloud Notes API. Requires the companion ocapps server.
- [ocphotos](https://github.com/gnacho/ocphotos) - Memories-style photo timeline, albums, map and duplicates on top of your OpenCloud files. Multi-user; requires the companion ocapps server.
- [OpenCloud Radio](https://github.com/GaijinSystems/opencloud-radio) - Listen to internet radio; station lists are playlist files in your own space
- [Euro-Office Desktop](https://github.com/palchrb/euro-office-desktop) - Make your OpenCloud portal show up (and stay) in the Clouds list of the [Euro-Office](https://github.com/Euro-Office/desktop-apps) desktop app (and probably ONLYOFFICE as well, once it ships the `opencloud` provider).
- [OpenCloud SID Player](https://github.com/GaijinSystems/opencloud-sidplayer) - Play Commodore 64 SID music, with a library for the [High Voltage SID Collection](https://www.hvsc.c64.org). Needs a CSP addition; the library also needs a reverse-proxy route.

### File Actions

- [Cast](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-cast) - Send images and videos from your OpenCloud to your Chrome Cast.
- [SimpleDMS integration](https://github.com/simpledms/opencloud-integration) - Send files from OpenCloud directly to [SimpleDMS](https://simpledms.eu).
- [Folder Icons](https://github.com/JulesMellot/opencloud-folder-icons) - Customize the icon of each folder from the context menu: icon catalog with search, colors or your own PNG/ICO image. Optionally replaces the built-in Grid / List views to show the icons there.
- [Unzip](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-unzip) - Unzip .zip files directly into the current folder.
- [Archive](https://github.com/e-onux/opencloud-archive) - Ever wished you could open a ZIP file in OpenCloud just like a folder? Browse archives, preview files (including office documents via Collabora), and extract only what you need. An optional companion service adds more archive formats, support for large archives, and virus scanning.
- [Duplicate Files](https://github.com/markussbk/oc-duplicates) - Fast duplicate file finder for OpenCloud using server-side precomputed checksums.

### File Sidebar Panels

- [Audio Information](https://github.com/opencloud-eu/web/blob/2137305f8ded7f845dc262c424b196742c76c9a0/packages/web-app-files/src/composables/extensions/useFileSideBars.ts#L166) - See audio file information like duration, author or title
- [EXIF / Image Information](https://github.com/opencloud-eu/web/blob/2137305f8ded7f845dc262c424b196742c76c9a0/packages/web-app-files/src/composables/extensions/useFileSideBars.ts#L145) - See EXIF information of photos

### Global Progress Bars

- [Nyan Cat](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-progress-bars) - A JS+CSS only Nyan Cat progress bar for the global loading state.

### Search providers

- [Calculator](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-calculator) - A calculator search provider for the global search.

### Webmail

- [Roundcube](https://github.com/mschneider82/opencloud-webmail) - Connect your roundcube instances with autologin

### Calendar

- [Planner](https://github.com/r1cht4/opencloud-planner) - Calendar, contacts and tasks for OpenCloud, backed by CalDAV/CardDAV (needs Radicale from opencloud-compose)
- [Web-Calendar](https://github.com/mschneider82/opencloud-web-calendar) - View and edit OpenClouds Calendar

### Misc

- [Pastebin](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-pastebin) - A pastebin app to share text snippets with others.
- [Importer](https://github.com/opencloud-eu/web-extensions/tree/main/packages/web-app-importer) - Import files from external clouds into your OpenCloud.
