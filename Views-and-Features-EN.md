# 📱 Immo-Boussole Views & Functional Modules Guide

This document provides a comprehensive overview of all 20 views and functional modules available in the **Immo-Boussole** web application.

---

## 🗺️ Functional Architecture Overview

Immo-Boussole is organized into 6 core functional domains:

```mermaid
flowchart TD
    subgraph M1["1. Real Estate Catalog & Evaluation"]
        V1["🏠 Dashboard (/)"]
        V2["📋 Listings Table (/listings/table)"]
        V3["🔍 Listing Detail (/listing/:id)"]
        V4["👀 To Review (/a-voir)"]
        V5["⭐ To Visit (/a-visiter)"]
    end

    subgraph M2["2. Collaboration & Agenda"]
        V6["📇 Contacts Manager (/contacts)"]
        V7["📅 Visits & Calendar (/visites)"]
    end

    subgraph M3["3. Geospatial & Commute"]
        V8["🗺️ Interactive Map (/carte)"]
        V9["🚫 Zone Management (/zones)"]
        V10["🚗 Commute & Travel Times (/distance-temps)"]
        V11["📍 Amenities & POIs (/points-interet)"]
    end

    subgraph M4["4. AI & Automated Sourcing"]
        V12["🎯 Ideal Property Profile (/profile/ideal)"]
        V13["🤖 AI Assistant (/chat)"]
        V14["⚡ Ready Searches (/searches/ready)"]
        V15["⏰ Scheduled Scraping (/searches/auto)"]
    end

    subgraph M5["5. Data Quality & Maintenance"]
        V16["🔍 Duplicate Hunt (/duplicates/hunt)"]
        V17["🛠️ Listings Repair (/listings/repair)"]
    end

    subgraph M6["6. Administration & User Settings"]
        V18["👥 User Management (/admin/users)"]
        V19["⚙️ System Maintenance (/admin/maintenance)"]
        V20["👤 User Profile & OAuth (/profile)"]
    end
```

---

## 1. 🏠 Real Estate Catalog & Property Evaluation

### 1.1. Dashboard (`/`)
- **Route**: `/`
- **Purpose**: Central hub providing an executive summary of your real estate search campaign.
- **Key Capabilities**:
  - **KPI Metric Cards**: Real-time counter of total listings, newly discovered properties, active listings, and listings that disappeared/sold on portals.
  - **Recent Activity Feed**: Chronological stream of newly scraped or manually ingested listings with thumbnail previews, prices, and locations.
  - **Quick Status Filters**: One-click toggles to filter listings by status (New, Active, To Review, To Visit, Archive, Blacklisted).
  - **Price Trends & Drops**: Visual indicators highlighting recent price decreases or increases.

![Dashboard View](images/views/dashboard.png)

### 1.2. Listings Table (`/listings/table`)
- **Route**: `/listings/table`
- **Purpose**: High-density data grid for multi-criteria searching, sorting, and batch management.
- **Key Capabilities**:
  - **Multi-Criteria Filter Bar**: Filter by price range, minimum area, number of rooms/bedrooms, energy class (DPE), city/postal code, and origin portal.
  - **Customizable Columns**: Toggle visibility of columns (price/m², land tax, HOA charges, date added, evaluation score).
  - **Batch Actions**: Bulk mark as "To Visit", archive, delete, or re-scrape multiple listings simultaneously.
  - **Direct Status Toggles**: Update a property's workflow state directly from the table without opening the detail view.

![Listings Table View](images/views/listings_table.png)

### 1.3. Listing Detail Dossier (`/listing/{id}`)
- **Route**: `/listing/{id}`
- **Purpose**: Exhaustive single-property dossier centralizing all media, financial metrics, diagnostics, notes, and third-party integrations.
- **Key Capabilities**:
  - **Photo Gallery & Lightbox**: High-resolution local photo carousel with fullscreen zoom and floorplan viewer.
  - **Financial Metrics**: Automated calculation of price per square meter (€/m²), estimated notary fees, monthly mortgage estimates, land taxes, and HOA fees.
  - **Energy Diagnostics**: Visual gauges for Energy Performance (DPE) and Greenhouse Gas emissions (GES).
  - **Agency & Negotiator Widget**: Linked agency contact card with one-click direct phone dial, email dispatch, and WhatsApp integration.
  - **Collaborative Evaluations**: Multi-user independent star ratings, custom criteria scores (light, neighborhood, layout), and pros/cons lists.
  - **Document Attachments**: Upload and store PDF property brochures, official diagnostics, floor plans, and seller correspondence.
  - **Georisques Natural Hazards**: Direct widget showing flood, seismic, clay shrinkage, and radon risk levels for the property location.
  - **On-Site Visit Scheduling**: Schedule a property visit linked directly to the Visits Manager.

![Listing Detail Dossier](images/views/listing_detail.png)

### 1.4. To Review / "À voir" (`/a-voir`)
- **Route**: `/a-voir`
- **Purpose**: Triage inbox displaying all newly discovered or imported properties that require initial review.
- **Key Capabilities**:
  - Distills incoming feed down to unreviewed properties.
  - Quick action buttons to shortlist ("Add to Visit"), approve, or archive.

![To Review View](images/views/to_review.png)

### 1.5. To Visit / "À visiter" (`/a-visiter`)
- **Route**: `/a-visiter`
- **Purpose**: Focused shortlist of properties marked as high potential and selected for physical on-site visits.
- **Key Capabilities**:
  - Quick access to properties awaiting phone contact or visit scheduling.
  - Direct links to schedule dates and times.

![To Visit View](images/views/to_visit.png)

---

## 2. 👥 Collaboration, Contacts & Agenda

### 2.1. Contacts Manager (`/contacts`)
- **Route**: `/contacts`
- **Purpose**: Unified address book for real estate agencies, individual brokers, notaries, and private sellers.
- **Key Capabilities**:
  - **Agency Directory**: Store agency names, addresses, phone numbers, email addresses, and website URLs.
  - **Negotiator Profiling**: Link specific agents to agencies and track their responsive track record.
  - **Linked Listings History**: Automatically lists every property in your database represented by that specific agency or broker.
  - **Google Contacts Sync**: Bidirectional synchronization with your connected Google account.

![Contacts Manager View](images/views/contacts.png)

### 2.2. Visits Manager (`/visites`)
- **Route**: `/visites`
- **Purpose**: Comprehensive visit scheduler and post-visit debriefing manager.
- **Key Capabilities**:
  - **Visit Lifecycle Tracking**: Manage visits across phases (Scheduled, Completed, Cancelled, Follow-up Required).
  - **Calendar View & Agenda**: Timeline view of upcoming visits with property thumbnails, addresses, and agency phone numbers.
  - **Post-Visit Debriefs**: Dedicated forms to capture visit notes, on-site photos, negotiated price offers, and revised ratings.
  - **Google Calendar Sync**: Automatic sync with Google Calendar including address location and reminder notifications.

![Visits Manager View](images/views/visits.png)

---

## 3. 🗺️ Geospatial Intelligence & Proximity

### 3.1. Interactive Map (`/carte`)
- **Route**: `/carte`
- **Purpose**: Fullscreen geospatial exploration of all cataloged listings with dynamic layers.
- **Key Capabilities**:
  - **Marker Clustering & Heatmaps**: Interactive clustering grouping properties by neighborhood with price tooltips.
  - **Status & Price Color Coding**: Color-coded pins (New, Active, To Visit, Visited, Price Drop).
  - **Zone Overlays**: Display preferred search perimeters and forbidden zones directly on the map.
  - **Custom POI Layer**: Overlay nearby train stations, schools, and custom points of interest.

![Interactive Map View](images/views/interactive_map.png)

### 3.2. Zone Management (`/zones`)
- **Route**: `/zones`
- **Purpose**: Spatial perimeter editor to enforce geographic preferences.
- **Key Capabilities**:
  - **Preferred Search Zones**: Draw custom polygons or radius circles for target neighborhoods.
  - **Forbidden / Blacklisted Zones**: Define exclusion perimeters (e.g. noisy avenues, flood-prone areas, unwanted sectors). Newly scraped listings falling within forbidden zones are automatically tagged or filtered out.

![Zone Management View](images/views/zones.png)

### 3.3. Commute & Travel Times (`/distance-temps`)
- **Route**: `/distance-temps`
- **Purpose**: Commute matrix calculating distances and durations from listings to your daily life destinations.
- **Key Capabilities**:
  - **Reference Destinations**: Define key locations (workplace, schools, sports facilities, family).
  - **Multimodal Routing**: Compute driving, cycling, and public transit durations for each property.
  - **Threshold Warnings**: Visual alerts for listings exceeding maximum acceptable commute thresholds.

![Commute and Travel Times View](images/views/commute_times.png)

### 3.4. Points of Interest & Amenities (`/points-interet`)
- **Route**: `/points-interet`
- **Purpose**: Proximity scanner calculating distance to vital neighborhood amenities.
- **Key Capabilities**:
  - **OpenStreetMap Overpass API**: Query real-time surrounding infrastructure (train stations, bus stops, primary/secondary schools, bakeries, pharmacies, supermarkets).
  - **Walking Distance Metrics**: Calculate exact walking distances (e.g., 5-minute walk to train station).

![Points of Interest and Amenities View](images/views/points_of_interest.png)

---

## 4. 🤖 AI Insights & Automated Sourcing

### 4.1. "Ideal Property" Profile (`/profile/ideal`)
- **Route**: `/profile/ideal`
- **Purpose**: Dynamic machine-synthesized search profile based on your highest-rated properties.
- **Key Capabilities**:
  - **Pattern Recognition**: Automatically identifies recurring features across 4-star and 5-star listings (e.g. minimum garden size, optimal price/m², DPE preference, preferred heating type).
  - **Dealbreaker Identification**: Highlights recurring drawbacks from rejected listings.
  - **Automated Fit Score**: Generates a matching percentage score (0-100%) for every incoming listing against your ideal profile.

![Ideal Property Profile View](images/views/ideal_profile.png)

### 4.2. AI Assistant (`/chat`)
- **Route**: `/chat`
- **Purpose**: Conversational AI assistant powered by Ollama (or local LLMs) with direct context of your listings database.
- **Key Capabilities**:
  - **Natural Language Inquiries**: Ask questions like *"Which 3-bedroom houses in Lyon have a garden under €400k?"* or *"Compare listing #12 and #45 on land tax and energy efficiency."*
  - **Listing Synthesis & Negotiation Tips**: Generate property summaries and customized questions for real estate agents prior to visits.

![AI Assistant Chat View](images/views/ai_assistant.png)

### 4.3. Ready Searches (`/searches/ready`)
- **Route**: `/searches/ready`
- **Purpose**: Library of pre-configured search queries across real estate platforms.
- **Key Capabilities**:
  - **Multi-Portal Support**: Store search URLs for LeBonCoin, SeLoger, Figaro Immobilier, BienIci, LogicImmo, IAD France, Notaires, etc.
  - **On-Demand "Force Search"**: Trigger immediate scraping of a single search or all ready searches in parallel.

![Ready Searches View](images/views/ready_searches.png)

### 4.4. Automated Scheduled Searches (`/searches/auto`)
- **Route**: `/searches/auto`
- **Purpose**: Background scraping scheduler configuration and monitoring.
- **Key Capabilities**:
  - **Hourly Scraping Engine**: Automated background executor running hourly cycles from 6:00 to 22:30.
  - **Proxy Allocation**: Assign residential proxy pools to bypass anti-bot challenges (Cloudflare, DataDome).
  - **Scrape History & Logs**: Monitor new listings found per cycle, HTTP response codes, and execution duration.

![Scheduled Automated Searches View](images/views/scheduled_searches.png)

---

## 5. 🔍 Data Quality, Deduplication & Maintenance

### 5.1. Duplicate Hunt (`/duplicates/hunt`)
- **Route**: `/duplicates/hunt`
- **Purpose**: Cross-portal duplicate detection engine to prevent catalog clutter when multiple agencies advertise the same property.
- **Key Capabilities**:
  - **Perceptual Image Hashing (dHash / pHash)**: Compares listing photos using bitwise distance to find identical visual matches across platforms.
  - **Fuzzy Attribute Matching**: Correlates identical surface area, price, room count, and neighborhood.
  - **Merge & Link Tool**: Group duplicates into a single master listing while preserving all source portal links and historical price variations.

![Duplicate Hunt View](images/views/duplicate_hunt.png)

### 5.2. Listings Repair (`/listings/repair`)
- **Route**: `/listings/repair`
- **Purpose**: Diagnostic toolkit to audit and fix inconsistent listing data.
- **Key Capabilities**:
  - **Geocoding Fixes**: Detect and fix listings missing latitude/longitude coordinates via postal code address repair.
  - **Image Validator**: Re-download broken or expired portal thumbnails.
  - **Re-Scraping Outdated Listings**: Re-trigger scraping on older listings to verify if they are still online or have changed prices.

![Listings Repair Diagnostic View](images/views/listings_repair.png)

---

## 6. ⚙️ User Management, Administration & Settings

### 6.1. User Management (`/admin/users`)
- **Route**: `/admin/users` *(Admin only)*
- **Purpose**: Multi-user account administration.
- **Key Capabilities**:
  - Create, modify, and deactivate user accounts.
  - Role-Based Access Control (Admin vs Standard User).
  - View and revoke user API keys.

![User Management View](images/views/user_management.png)

### 6.2. Administration & Maintenance (`/admin/maintenance`)
- **Route**: `/admin/maintenance` *(Admin only)*
- **Purpose**: System health, proxy pool management, and backup operations.
- **Key Capabilities**:
  - **Proxy Pool Monitor**: Test proxy latency, success rates, and residential node status.
  - **Database & Media Backup**: One-click export of SQLite database and local photos into a compressed ZIP archive.
  - **One-Click Restore**: Upload an archive to restore database state and photos.
  - **Cache & Log Cleaner**: Flush system caches and inspect application log files.

![Administration and Maintenance View](images/views/admin_maintenance.png)

### 6.3. User Profile & Security (`/profile`)
- **Route**: `/profile`
- **Purpose**: Personal user settings, credential management, and OAuth integrations.
- **Key Capabilities**:
  - Update passwords and email settings.
  - **Google OAuth Integration**: Connect Google Calendar and Google Contacts tokens.
  - **Personal API Keys**: Generate Bearer tokens for connecting the WebExtension or external MCP clients.

![User Profile and Security View](images/views/user_profile.png)

---

## 🔗 Related Wiki Guides

- [Architecture & Ecosystem Overview](Architecture-Overview-EN)
- [WebExtension Setup & Usage](WebExtension-Setup-EN)
- [Fleet Orchestrator Operations](Orchestrator-Setup-EN)
- [Docker & Cloudflare Deployment](Installation-Docker-EN)
- [Documentation Standards](Documentation-Standards-EN)
