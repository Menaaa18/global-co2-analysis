# Global CO2 Emissions Analysis

## Overview
This project explores the relationship between economic growth and global CO2 emissions over time. It investigates whether economic development leads to increased carbon emissions or if countries are transitioning toward sustainable growth through cleaner energy adoption.

## Problem Statement
Economic growth has historically been linked to rising carbon emissions, contributing to climate change.  
This project aims to answer:  
**Can economic growth be decoupled from CO2 emissions through sustainable practices?**

## Objective
- Analyze the relationship between GDP and CO2 emissions  
- Evaluate the impact of renewable and low-carbon energy adoption  
- Measure carbon efficiency (CO2 per unit of GDP) across countries  

## Dataset
This project integrates three major datasets:
- CO2 and Greenhouse Gas Emissions (Our World in Data)  
- World Development Indicators (World Bank)  
- Atmospheric CO2 Concentration (NOAA) fileciteturn2file0L13-L20  

## Methodology
- Data Integration using SQL (joins across datasets by country and year)  
- ETL Pipeline:
  - Data cleaning and standardization (ISO country codes)  
  - Handling missing values and outliers  
- Feature Engineering:
  - Carbon intensity (CO2/GDP)  
- Analysis:
  - Correlation analysis between GDP and emissions  
  - Trend analysis across income classifications  
  - Visualization using Python  

## Key Insights
- Economic growth is generally associated with higher CO2 emissions  
- Some high-income countries show signs of **decoupling growth from emissions**  
- Renewable energy adoption contributes to reducing emissions growth  
- Carbon efficiency has improved in certain regions over time fileciteturn2file0L5-L10  

## Technical Approach
- SQL for large-scale data querying and joins  
- Python (Pandas, Seaborn) for analysis and visualization  
- Indexing and query optimization for performance  

## Business / Policy Impact
- Supports climate policy decisions  
- Highlights importance of renewable energy investment  
- Provides insights into sustainable economic development  

## Challenges
- Data alignment across multiple sources  
- Missing data for certain countries/years  
- Handling large datasets efficiently  

## Tools & Technologies
- Python (Pandas, NumPy, Seaborn)  
- SQL (PostgreSQL / SQLite)  
- Data Engineering (ETL pipelines)  

