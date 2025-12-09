🌲 **National Parks Information System**

A full-stack data analytics system for exploring U.S. National Parks, including parks, campgrounds, and alerts using the official National Park Service API (NPS API).
Built with FastAPI, SQLModel, PostgreSQL/SQLite, and a Streamlit dashboard for visualization.

📌 **Overview**

The National Parks Information System retrieves real-time data from the NPS API, stores it in a relational database, exposes a REST API for querying and analytics, and provides an interactive dashboard for users to explore the data.

✨ Key Features

Automated ingestion of parks, campgrounds, and alerts from NPS API

Relational data storage using SQLModel + SQLite/PostgreSQL

REST API built with FastAPI

Full CORS-enabled backend for public or frontend access

Interactive Streamlit dashboard

Advanced analytics endpoints (SQL queries)

Search & filtering for alerts and campgrounds

Fully container-ready (Docker), deployable to cloud platforms

Fully tested with pytest

🏗️ **Architecture**

NPS API → Data Ingestion (Python) → SQL Database 
           ↓
   FastAPI Backend → REST API → Streamlit Dashboard

**Database Models**

The system uses SQLModel to define the following tables:

**Park**

Field	        Type
park_id	      str (PK)
name	        str
states	      str
latitude	    float
longitude	    float
description	  text
url	          str

**Campground**

Field	          Type
campground_id	  str (PK)
park_id	        FK → Park
name	          str
total_sites	    int
reservation_url	str

**Alert**

Field	          Type
alert_id	      str (PK)
park_id	        FK → Park
title	          str
category	      str
description	    text
date_created	  str

Data Ingestion
A Python script fetches and stores live data from the NPS API: python scripts/ingest_nps.py
This script updates:
**Parks
Campgrounds
Alerts**

🧩 **Backend API (FastAPI)**
Run backend: uvicorn backend.app.main:app --reload --port 8000

**Endpoints**
📍 **Parks**
GET /parks → All parks
GET /parks/{park_id} → Park details
GET /parks/{park_id}/campgrounds
GET /parks/{park_id}/alerts
🚨 **Alerts**
GET /alerts/search?keyword=
🏕️ **Campgrounds**
GET /campgrounds
GET /campgrounds/search?min_sites=
📊 **Analytics**
/analytics/top-alert-parks
/analytics/avg-campsites
/analytics/campground-capacity
/analytics/recent-closure-parks
/analytics/alerts-per-category
/analytics/parks-large-campgrounds

**Frontend Dashboard (Streamlit)**
Run: streamlit run frontend/app.py
**Dashboard Features**
Park list
Park map
Search alerts
Search campgrounds
Analytics tables (top parks, capacity by state, etc.)

**Deployment**
The backend can be deployed to Render, Railway, Fly.io, or Docker.
The frontend can be deployed to Streamlit Cloud or a container host

🛠️ **Technologies Used**

FastAPI
SQLModel / SQLAlchemy
SQLite / PostgreSQL
Streamlit
Requests / httpx
Pytest
Render (deployment)
NPS API

📄 **Project Purpose**
This project was developed as part of an academic term project to demonstrate:
Data ingestion from public APIs
Backend API development
Database modeling
Analytical SQL queries
Dashboard visualization
Cloud deployment
