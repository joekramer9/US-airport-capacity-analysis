# US-airport-capacity-analysis
## Project Overview

This project analyzes operational pressure and capacity across the top 20 U.S. metro-area airport systems by combining passenger volume, TSA screening infrastructure and airport footprint data.
The objective is to evaluate how efficiently airports handle passenger demand through multiple lenses, including security throughput, spatial efficiency and infrastructure distribution. Metro areas were included based on population size, and multi-airport systems were defined as metro areas with at least two airports handling over 1 million annual passengers.
By integrating historical TSA wait time data with more recent passenger and infrastructure metrics, this dashboard highlights structural differences in how airport systems scale with demand.

## Process

• Collected and integrated multiple datasets, including TSA wait time reports (2006–2015), airport passenger volume (2023), TSA screening lane estimates, and airport gate counts.
• Cleaned and standardized a large TSA wait time dataset (2006–2015), which required resolving inconsistencies in formatting, airport naming, and time-based records. AI-assisted tools were used to accelerate data cleaning and transformation.
• Standardized airport naming conventions and grouped airports into metro-area systems to enable consistent comparison across regions.
• Built a master dataset combining all variables, enabling cross-metric analysis at both the airport and metro level.
• Created calculated metrics:
Passenger Density (Passengers per Acre)
Checkpoint Pressure (Gates per TSA Screening Lane)
• Developed pivot tables and interactive visualizations, then integrated them into a unified Excel dashboard with slicers for dynamic filtering by metro size and airport system.

## Key Insights

• Multi-airport metro areas consistently demonstrate stronger TSA throughput efficiency, suggesting that distributed infrastructure helps reduce security bottlenecks compared to single-airport systems.
• Among the top-performing metro systems, Washington/Baltimore, the Bay Area, Boston and Orlando show the strongest balance of infrastructure and throughput efficiency.
• In contrast, New York City’s three-airport system exhibits some of the highest levels of congestion for the time period, indicating that high demand can overwhelm even distributed systems when infrastructure scaling lags behind.
• Individual airports such as Miami International, Chicago O’Hare, and Los Angeles International show some of the most severe congestion challenges relative to their infrastructure.
• Ronald Reagan Washington National Airport stands out as one of the most TSA-efficient airports in the dataset. Despite operating on one of the smallest physical footprints and maintaining one of the highest passenger densities, its TSA wait times remain significantly below the overall average, indicating highly efficient security throughput.
• Passenger density and checkpoint pressure do not always move together, highlighting that space efficiency and security efficiency are distinct operational challenges.

## Final Conclusion

Airport performance cannot be evaluated using passenger volume alone. By incorporating infrastructure and spatial metrics, this analysis reveals deeper insights into how airport systems manage congestion and scale operations.
Multi-airport metro systems generally provide structural advantages in distributing passenger load, but high-demand regions can still experience significant bottlenecks when infrastructure investment does not keep pace with growth.
Metrics such as checkpoint pressure and passenger density provide valuable tools for identifying inefficiencies and understanding how airports balance throughput, capacity, and land use. These findings can help inform future infrastructure planning and operational strategy aimed at improving passenger flow and system resilience.

## Metrics Used

• Checkpoint Pressure = Gates per TSA Screening Lane
• Passenger Density = Passengers per Acre

## Sources

• TSA Wait Time Data (2006–2015): Transportation Security Administration (TSA)  
• Passenger Volume (2023): Bureau of Transportation Statistics (BTS) – T-100 Air Carrier Data  
• TSA Screening Lanes: TSA operational benchmarks and airport checkpoint data  
• Airport Gate Counts: Official airport authority publications and infrastructure reports  

## Note

• TSA wait time data (2006–2015) is analyzed alongside more recent passenger and infrastructure data.  
• Metrics are intended to highlight relative trends and system relationships rather than precise real-time conditions.
