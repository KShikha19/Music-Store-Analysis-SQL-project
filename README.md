#Music #Store #Database #Analysis - SQL

🎯 Project Overview
This project analyzes a music store database containing information about customers, invoices, tracks, artists, albums, and genres. Using advanced SQL queries, I extracted meaningful insights to help the business make data-driven decisions in:

Market Strategy: Identifying high-performing geographic markets
Customer Analytics: Understanding spending patterns and preferences
Content Optimization: Analyzing genre and artist popularity
Event Planning: Selecting optimal locations for promotional events
Revenue Optimization: Identifying high-value customers and transactions


🚀 Business Problem
Challenge
The music store operates in a competitive digital marketplace and faces several key challenges:

Lack of geographic insights for targeted marketing
Unclear customer value segmentation for personalized engagement
Limited understanding of genre preferences across markets
Suboptimal event planning due to missing data-driven location analysis
Inefficient resource allocation in marketing and inventory management

Objective
Leverage transactional and customer data to generate actionable insights that will:

Optimize marketing spend and campaign ROI
Enhance customer experience through personalization
Improve promotional event location strategy
Maximize revenue from existing customer base


🗄️ Database Schema
The database consists of the following tables:
├── employee        # Employee information and job levels
├── customer        # Customer details (name, email, location)
├── invoice         # Purchase transactions
├── invoice_line    # Line items for each invoice
├── track           # Music track details
├── album           # Album information
├── artist          # Artist details
├── genre           # Music genre categories
├── media_type      # Track media formats
└── playlist        # User-created playlists
Entity Relationships:

Customer → Invoice → Invoice_Line → Track
Track → Album → Artist
Track → Genre


❓ Key Questions Analyzed
🔹 Level 1: Basic Queries

Who is the most senior employee based on job title?
Which countries have the most invoices?
What are the top 3 invoice totals?
Which city has the best customers for a promotional event?
Who is the best customer (highest spender)?

🔹 Level 2: Intermediate Queries

Who are all the Rock music listeners?
Which are the top 10 Rock artists by track count?
Which tracks are longer than average length?

🔹 Level 3: Advanced Queries

What is the most popular music genre for each country?
How much has each customer spent on each artist?


💻 Technologies Used

Database: BigQuery / MySQL 
Query Language: SQL
Concepts Applied:

Complex JOINs (INNER, LEFT, RIGHT)
Common Table Expressions (CTEs)
Subqueries
Aggregate Functions (SUM, COUNT, AVG)
GROUP BY and ORDER BY clauses
Window Functions





📊 Key Insights
🌍 Geographic Performance

Prague leads with the highest total invoice amount
USA generates the most invoices, followed by Canada and Brazil
India ranks 9th, indicating emerging market potential

🎸 Genre Preferences

Rock music dominates across USA, Canada, and Germany
Rock is the most popular genre globally by revenue
Market-specific genre preferences exist, requiring localized strategies

💰 Customer Behavior

Top 1% customers contribute significantly to overall revenue
Customer-artist affinity patterns identified for personalized recommendations
High-value transactions reveal premium customer segments

🎤 Content Analysis

Top Rock artists have extensive catalogs (100+ tracks)
Longer tracks indicate live performances and extended versions
Artist representation varies significantly across genres


💡 Recommendations
📍 Marketing & Events

Prioritize Prague, Mountain View, and London for promotional events
Allocate marketing budget based on geographic revenue contribution
Launch city-specific campaigns in top-performing markets

👥 Customer Engagement

Implement VIP loyalty program for top 10% spenders
Create genre-based customer segmentation for targeted email campaigns
Send personalized artist notifications to superfans

🎵 Content Strategy

Strengthen Rock genre catalog given its dominance
Expand representation of top-performing artists
Create curated playlists based on track length and genre preferences

📈 Revenue Optimization

Focus on high-value customer retention strategies
Cross-sell based on artist spending patterns
Develop tiered pricing for premium content

