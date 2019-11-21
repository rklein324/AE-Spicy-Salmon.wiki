### Project: Spicy Salmon

# An Analysis of the Declining Size of Salmon

#### Team Members:
Aarushi Bhatnagar  
Rebecca Klein  
Nitidh Lamsam  
Nahom Abi

##### Affiliation
Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019

### Problem situation
> Salmon are decreasing in size and living shorter lives in the Pacific Northwest, most prevalently in Alaska. Their smaller size also means laying fewer eggs, decreasing the size of the whole population. The stakeholders are the Alaskan residents for whom salmon is a large part of their diet, the fishermen, who lose profits from the decrease in total pounds of fish they catch, and the entire world who’s ecosystem is being affected by the change. There has to be a balance between catching enough salmon to eat or make a living, and leaving enough salmon to stop the decrease of the population. There is also a tension between those who put more emphasis on the world and the salmon’s health and those who have more of a monetary interest in selling the fish.  
>  
> This is important to us, because salmon are a big part of Seattle and the Pacific Northwest. We have the Ballard Locks, where you can see the salmon ladder. We have the Pike’s Place Fish Market, where you can see the fishmongers throwing the fish. Salmon is also a common meal in Seattle, as we have lots of fresh Salmon coming in from the nearby fishing. Because of all this, the decreasing size of salmon will have a large effect on our lives, so we want to investigate what exactly is causing this change.

##### What is the problem?
> The primary problem this dataset addresses is the decreasing size of salmon (Chinook (also known as king), coho (silver), chum (dog), and sockeye (red)) in Alaska. The decreasing size of salmon is impacting subsistence users, commercial fishermen, and ecosystem in a negative way. This reducing size means less food for people, less weight per salmon for commercial fishermen, and less nutrients in the ecosystem.The two main reasons for the reducing size of salmon may be that this may be their inability to acquire food at sea or their return at younger ages from the sea.

##### Why does it matter?
> The decreasing size of salmon is primarily impacting Alaska’s people, economy, and ecosystems. The subsistence users are catching the same number of salmon, but smaller in size, and are thus facing a reduction of nutrients, protein, and calories, which significantly impact their daily health. The commercial fishermen are losing profit as fish with less meet cannot be processed into high value products. Additionally, key aspects of Alaska’s ecosystems that rely on salmon nutrients are facing issues. The animals that rely on a salmon diet are getting less food and nutrients and most significantly smaller salmon are laying fewer eggs – thus reducing the overall salmon population.

##### How will it be addressed?
> Through the analysis of the salmon data sets, we plan to pinpoint some of the reasons for the reducing size of the salmon. We will need to mutate the data to get the exact information in the form we need. We will also be joining two data sets. We will be using line graphs to show the change in our data either over time or age when coming back to fresh water. The audience for our work is anyone who is interested in the reducing size of salmon and wondering what can be done about it.

### Research Questions
* How much are salmon decreasing in size?
* How much is the change in the age salmon are when returning to freshwater affecting the size of salmon?
* How is the amount of salmon being harvested affecting the size of salmon?

### The Data Sets
> The first data set we retrieved is the [Chinook salmon age, sex, and length data from major rivers in Southeast Alaska, from 1988-2017](https://knb.ecoinformatics.org/view/doi:10.5063/F11R6NSS). The data has 65,534 samples available (rows) and 16 columns of information.

### Information Visualizations
> In order to see how much salmon are changing in size over time, we used a line graph. We averaged the length for each year so that there is one numeric (ratio) value for each year (numeric interval). This is so that we can look at the overall change easier than we would in a scatter plot. We also chose a line graph over a bar chart because the length is not a frequency. We also added capabilities to split up by sex or by river, to get more specific information.  
>  
> When exploring how much the change in the age salmon are when returning to freshwater is affecting the size of salmon, we used a line graph as well. We averaged the size per age and compared that to the age to see how decrease in age results in a decrease in size. We also added capabilities to split up by sex or by river, to get more specific information.  
>  
> When looking at how the amount of salmon being harvested is affecting the size of salmon, we used a line graph looking at the amount of fish harvested over time. The data only had one point per year, so it is again a numeric ratio on the y-axis and a numeric interval on the x-axis, making this the perfect plot for viewing a trend over time. Because there was data for different types of salmon, there is a line for each with an option to select which species of salmon to show. We also allowed the user to choose what measurement of harvesting they want to look at, and the time frame to view.

### Technical description of Shiny application

> Before we started coding, we wanted to come up with a development process that will:
> 1) minimize the number of merge conflicts, 
> 2) enable us to iterate quickly, and 
> 3) make it easy to modify a component without breaking the rest of the application. After some discussion, we came up with the following structure.

> We downloaded the datasets in CSV format and put them in a folder called data. No R file should exist in that folder. We created a folder called analysis to store R files that work directly with dataframes. All the data loading, cleaning, experimentation, and manipulation is done by scripts in this folder. We plan to investigate the reason for the reducing size of salmon with these analysis scripts.

> In terms of library usage, we stuck with the ones we were familiar with and well-documented libraries which include the following:
> * _dplyr_: for data loading and dataframe manipulation
> * _plotly_ and ggplot2: for graph manipulation
> * _stringr_: for string manipulation

> The Shiny app’s entry point is app.R with app_ui.R handling the user interface and app_server.R containing the server. We split up the pages by individual files (i.e. one R script for a page) and put those scripts in a folder called pages. We, then, sourced each page in app_ui.R. That way, each of us can work on individual pages without getting in each other's way. It also helped modularize the application since the UI logic of each page is separate. Because the server is responsible for processing user input and giving appropriate data, it sources scripts in the analysis directory mentioned earlier. On the contrary, the UI has no access to the dataframes.

### Conclusion
> One of the main strengths of our project is that our data clearly shows a change over time. This concretely shows that salmon size is reducing, and thus we can further correlate age and harvesting to the size. Another strength of our project is the visualizations that help the viewers better understand and comprehend the change (we will be refining this before the final deliverable). One of the main lessons we learned is the importance of a correct data set that showed a change over time. If a data set did not have a large range of time, it became less reliable in terms of showing concrete changes. We also learned the strengths and weaknesses of the different visualization methods. In the future, we would like to pursue research on the reduction of salmon food in the water bodies where salmon are most commonly found.

### Acknowledgements

> We would like to thank the _Alaska Department of Fish and Game_ for collecting the data sets! Without their work, this project would not have been possible.

### References
[State of Alaska's Salmon and People](https://knb.ecoinformatics.org/portals/SASAP/Topics#thedecliningsizeandageofsalmon)  
[PBS - Shrinking Salmon](https://www.pbs.org/wgbh/evolution/library/10/3/l_103_02.html)  
[Demographic changes in Chinook salmon across the Northeast Pacific Ocean](https://onlinelibrary.wiley.com/doi/full/10.1111/faf.12272)

### Appendix 1: Data Dictionary

### Appendix 2: Reflections

### Appendix 3: Use of Envisioning Cards
> We used the envisioning cards about stakeholders to fully understand everyone who might be impacted by the reduction in salmon size. We also saw through the envisioning cards how the different political stances could impact the problem situation.