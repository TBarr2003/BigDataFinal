# BigDataFinal
US Flight Delay Analytics Pipeline

A large-scale Big Data engineering pipeline built to ingest, clean, aggregate, and visualize US domestic flight performance data from the Bureau of Transportation Statistics. The pipeline processes over 12 million flight records spanning 2023 and 2024, covering every major US carrier and airport.
The project is built on Apache Cassandra as the core distributed data platform, chosen specifically for its ability to handle time-series data at scale with partition-based querying across routes, carriers, and date ranges. The full pipeline runs through three layers — raw ingestion, cleaning and transformation, and aggregated analytics — all stored back into Cassandra.
