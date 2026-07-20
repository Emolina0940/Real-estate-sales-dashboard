# Real-estate-sales-dashboard

An interactive and dynamic Excel dashboard designed to analyze and evaluate the performance, financial impact, and operational efficiency of real estate transactions (sales and rentals) across various provinces.

---

## 📊 Project Overview

This dashboard transforms raw transactional real estate data into actionable business insights, allowing stakeholders to monitor revenue trends, property distributions, operational efficiency, and customer sentiment simultaneously.

### Key Metrics & Visualizations Included:
* *Customer's Satisfaction:* A gauge chart tracking the average customer satisfaction score (currently at *4.2/5.0*).
* *Properties Distribution:* A column chart showing the volume of transactions broken down by property type (Casa, Departamento, Depósito, Estacionamiento, Local, Oficinas, Terreno).
* *Efficiency KPIs:* Donut charts highlighting operational metrics, specifically the volume of *Sales* and the *On-Time* delivery/processing rate (currently at *25%*).
* *Earnings Evolution:* A horizontal bar chart visualizing historical revenue trends from *2016 to 2019*, complemented by a geographic map visualization of the active provinces.

---

## 🛠️ Technical Implementation (Excel Architecture)

To build a professional, scalable, and high-performing analytical tool within Excel, the following features and best practices were implemented:

### 1. Data Modeling & Pivot Tables
* *Centralized Data Model:* Built upon a structured master data table with clear data types to avoid calculation errors and optimize file performance.
* *Dynamic Aggregations:* Utilized hidden background *Pivot Tables (Tablas Dinámicas)* to handle all underlying calculations, percentages, and metrics, isolating raw data from the presentation layer.

### 2. Advanced Interactive Elements
* *Cross-Filtering Slicers (Segmentadores):* Implemented interconnected slicers to let users filter the entire dashboard instantly by:
  * *Years (Años):* 2016, 2017, 2018, and 2019.
  * *Operation Type (Operación):* Alquiler (Rent) vs. Venta (Sale).
  * *Property Type (Tipo de Inmueble):* 7 distinct real estate categories.
  * *Location (Provincia):* Regional filtering for Cádiz, Córdoba, Málaga, and Sevilla.

### 3. UI/UX & Dashboard Design
* *Custom Theme & Layout:* Designed using a cohesive, modern dark-green color palette to establish a strong visual hierarchy and clean separation of key performance areas.
* *Streamlined View:* Configured advanced workbook window properties (hiding gridlines, row/column headers, and sheet tabs) to deliver a clean, application-like user experience.


<img width="1866" height="801" alt="image" src="https://github.com/user-attachments/assets/b13ad716-98b9-4a28-9967-a720c2d13d41" />
