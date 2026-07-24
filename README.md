# Goodreads Big Data Marketing Analysis

## Overview

This group project applies big-data techniques to the Goodreads catalogue and review data to explore a central marketing challenge: high-quality books can remain largely invisible while reader attention concentrates on a small number of established titles.

Using PySpark, the project transformed catalogue, review and reader-behaviour data into analytical insights designed to support book discovery, audience segmentation and near real-time marketing decisions.

The analysis was developed for the Big Data for Marketing course within the Master's in Data-Driven Marketing at NOVA IMS.

---

## Business Problem

Goodreads contains a large catalogue of books, but visibility is unevenly distributed.

Well-known titles receive substantial attention, while books of comparable quality may receive far fewer ratings and reviews. This creates a discoverability problem for readers, publishers and digital platforms.

The project aimed to use large-scale catalogue and review data to:

- Identify high-quality but underexposed books
- Understand differences between reader groups
- Analyse relationships within the co-reading network
- Detect emerging review activity
- Support more targeted and scalable marketing actions

---

## Dataset

The analytical dataset included approximately:

- 13,500 books
- 1.1 million reader reviews
- 16,800 active readers
- More than 44,000 co-reading network links

The raw catalogue contained 13,525 titles, with 13,498 retained after cleaning and validation.

The review dataset included 1,104,518 analysis-ready records.

---

## Analytical Workflow

The project followed four broad stages:

1. Catalogue and review profiling
2. Discoverability analysis and modelling
3. Reader and network analysis
4. Near real-time monitoring and marketing recommendations

---

## Hidden Gems Analysis

The project investigated books that received strong ratings but substantially less exposure than established bestsellers.

Three broad book segments were identified:

- Iconic Bestsellers
- Mid-Tier Fiction
- Hidden Gems

The analysis identified 1,715 Hidden Gems, representing approximately 12.7% of the analysed catalogue.

These books had an average rating close to that of the bestseller segment but received approximately 22 times fewer ratings. This suggested that the principal issue was visibility rather than perceived quality.

---

## Reader Segmentation

Active readers were profiled according to their reviewing behaviour.

K-means clustering identified three reader archetypes:

### Enthusiastic Generalists

Readers who engage broadly with books and tend to provide positive ratings.

### Demanding Critics

More selective readers with higher expectations and stricter rating behaviour.

### Community Influencers

Highly active readers with greater potential to support organic discovery and amplify lesser-known titles.

The final groups included:

- 43.5% Enthusiastic Generalists
- 40.6% Demanding Critics
- 15.9% Community Influencers

These segments were subsequently compared with book groups to support differentiated marketing strategies.

---

## Key Findings

The analysis found that:

- A considerable number of highly rated books receive significantly less exposure than established titles.
- The identified Hidden Gems were rated almost as highly as bestsellers but had approximately 22 times fewer ratings.
- Reader behaviour could be divided into three meaningful archetypes.
- Community Influencers represented a smaller but strategically valuable audience for organic discovery.
- Reader-book relationships provided additional information beyond ratings alone.
- Near real-time review monitoring could help identify both emerging opportunities and reputational risks.

---

## Marketing Recommendations

### Activate Community Influencers

Provide influential readers with early access to Hidden Gem candidates, curator recognition and opportunities to support discovery.

### Develop Segment-Specific Campaigns

Adapt book positioning and communication according to the motivations and reviewing behaviour of each reader archetype.

### Support the Invisible Long Tail

Increase the visibility of isolated and underexposed books through editorial placement, similarity-based recommendations and stronger social proof.

### Operationalise the Discoverability Framework

Use the discoverability score and classification outputs as decision-support tools for editorial and marketing teams.

---

## Why Spark?

The project combined several Spark components within a single environment:

- **SparkSQL** for distributed querying and large joins
- **SparkML** for clustering and classification
- **GraphFrames** for network analysis
- **Structured Streaming** for near real-time review monitoring
- **RDD and MapReduce operations** for distributed text analysis

The workflow was designed as a scalable prototype that could be adapted to datasets exceeding the capacity of a single machine.

---

## Limitations

The project should be interpreted as an academic prototype.

Key limitations include:

- The analysis used a subset of the wider Goodreads platform.
- Review and rating data may contain behavioural and selection biases.
- The Hidden Gem definition depends on the selected thresholds and analytical variables.
- The streaming data were simulated rather than received from a live production system.
- Production deployment would require further infrastructure, testing and model monitoring.
- Marketing recommendations would need experimental validation before full implementation.
