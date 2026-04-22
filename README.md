<<<<<<< HEAD
Project Proposal 2: Mapping Geopolitical Power Through Trade Dependency Networks - - 
When a country relies heavily on one other country for something critical, like a raw 
material or a key manufactured input, that reliance is a form of leverage. The 
dependent country can be pressured, sanctioned, or simply left vulnerable if the 
supplier decides to stop exporting. I want to build a system that maps out those 
relationships across global commodity trade and makes the underlying power 
structure visible and measurable. My background is in quantitative economics so I 
already have intuition for how trade flows work conceptually. This project is about 
applying data science tools to make that intuition rigorous. 
I'll use UN Comtrade data, which tracks bilateral trade flows between countries by 
commodity, to build a directed graph where the edges represent how dependent one 
country is on another for a specific good. From there I'll apply network analysis 
techniques to identify which countries sit in positions of structural power, build a 
vulnerability score for each country that captures how dangerously reliant they are on 
a single supplier, and model what happens to the network when a major exporter 
suddenly drops out. I'll validate the whole thing against cases we already know the 
answer to before using it to find less obvious dependencies. 

By Week 5: - 
Rather than pulling all trade data at once, which would produce a graph too dense to 
interpret, I'll focus on four commodity categories where supply concentration 
actually matters geopolitically: semiconductors, rare earth minerals, oil and natural 
gas, and grain. I'll write a pipeline that pulls the Comtrade data, filters to those 
categories, and computes a dependency ratio for each country pair: not the raw 
volume of trade but the fraction of a country's total imports of that commodity that 
comes from one specific source. That ratio is what actually captures leverage. A 
country supplying 80% of another's rare earth imports has real power over them 
regardless of whether that's a large or small absolute quantity. I'll build the graph from 
those ratios and do a basic sanity check to make sure the data looks reasonable 
before moving forward. 

By Week 7: - 
I'll compute PageRank and betweenness centrality on the graph. PageRank will 
surface countries that many others depend on, especially when those dependents 
are themselves relied upon by others. Betweenness centrality will find countries that 
act as chokepoints in global supply chains. I'll document where the two metrics agree 
and where they differ, since the disagreements tend to be the most interesting cases 
analytically. I'll also compute a vulnerability score for each country and commodity 
using the Herfindahl-Hirschman Index, which I'm repurposing here from its standard 
use in economics. Instead of measuring how concentrated a market is across firms, 
I'm using it to measure how concentrated a country's import sources are for a given 
commodity. A country sourcing most of a critical import from a single supplier scores 
close to 1 and is highly exposed. A country spread evenly across many suppliers 
scores close to 0 and is much more resilient. Finally I'll implement a shock 
simulation: remove a major exporter from the graph and see which countries are 
directly hit and which are hit indirectly. I'll run this against Russia's gas exports pre
2022 and China's rare earth dominance as known validation cases before drawing 
any new conclusions. If the vulnerability scores and centrality measures show 
sufficient signal at this stage, I will also explore training a classifier to predict which 
country-commodity pairs are at risk of supply disruption, using historical shock 
events as labels. 

By the final due date: - 
Once the model is validated I'll use it to find dependencies that aren't already in the 
news cycle: countries with high vulnerability scores for commodities that haven't 
made headlines yet. I'll build an interactive visualization where the graph is filterable 
by commodity, with node size reflecting how much structural leverage a country 
holds and edge width reflecting the strength of the dependency. The final write-up will 
compare centrality scores across commodities, highlight countries that show up as 
powerful across multiple supply chains at once, and present the shock simulation 
results with clear before and after comparisons. The video will walk through the graph 
live and focus on the most surprising things the model found.
=======
# ADA-Final-Project-John-Nono
>>>>>>> 97a3c8922815038444ec51be3eee50baac5e4248
