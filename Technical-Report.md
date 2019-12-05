### Project: Shrinking Salmon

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
**FIRST DATA SET: SIZE AND AGE**

##### Name of data set
> The first data set we found is the size and age of the salmon: Metadata: Chinook salmon age, sex, and length data from major rivers in Southeast Alaska, 1988-2017. 
  
##### Who creates it?
> The creator of this data is the Alaska Department of Fish and Game, Division of Commercial Fisheries, Southeast Region and Bert Lewis.

##### Why was it created?
> It was created to see the Chinook salmon age, sex, and length data from major rivers in Southeast Alaska, between 1988-2017. These data can help researchers estimate population growth rates, age-class distribution and population demographics. Knowing population demographics, growth rates and trends is particularly valuable to fisheries managers who must perform population assessments to inform management decisions.

##### Where did you access it?
> We retrieved this data from the knb website: https://knb.ecoinformatics.org/view/doi:10.5063/F11R6NSS

##### What represents an observation?
> This table shows the length of the salmon observed from 4 different rivers with a variety of age, sex, year, and date. 

##### What variables does each observation have?
> Sample date, year, location, species, sex, length, cardNo, fishNum, SASAP.Region, District, Sub.District, ASL Project Type, Fresh water age, Salt water age, sub system, and source.

##### How big is the data set?
> The data has 65,534 samples available (rows) and 16 columns of information.

##### Strengths and weaknesses
> One strength this data set has is it's possible relationship with the future (see The Long Now envisioning card). It could be used now to predict future data, or used in the future to see how things went wrong. One weakness it has is that the age calculation is recorded in European Notation, which is not obvious unless you read the data set description and means some people may understand the data differently (see the Accounting for Culture envisioning card). Another weakness is the many missing pieces of data it has

##### How you organized, cleaned, reshaped
> We decided to only take the date, year, species, sex, length, and age into consideration as we believe that these variables are essential for our findings. We would drop the columns that have no value, for example, species.

##### How missing values are handled
> We decided to ignore all the “N/A” data in the table by filtering out the columns with all the important information first, and then drop the N/A. We did make a summary of the missing data to reference in our analysis

**SECOND DATA SET: HARVESTING**

##### Name of data set
> The second data set we found is the All Salmon Species Combined Historical Harvest Rankings 
  
##### Who creates it?
> The creator of this data is the Alaska Department of Fish and Game (ADF&G).

##### Why was it created?
> It was created to show the history of the harvest of salmon from 1975-2018, and able to convert to the number of pounds and estimated ex vessel value.

##### Where did you access it?
> We retrieved this data from the Official Alaska State website: https://www.adfg.alaska.gov/index.cfm?adfg=commercialbyfisherysalmon.salmon_combined_historical

##### What represents an observation?
> The table shows the year and the number of fish harvested as well as the number of pounds and estimated ex vessel value. 

##### What variables does each observation have?
> Year, the number of fish, pounds, estimated ex vessel value (nominal)

##### How big is the data set?
> The data has 44 samples available (rows) and 4 columns of information.

##### Strengths and weaknesses
> One strength, similar to the other data set(see The Long Now envisioning card), is that it could be used now to predict future data, or used in the future to see how things went wrong. One weakness is the limited applicability of the data (see the Crossing National Boundaries envisioning card). Specifically, the data is about Alaska which is not as useful for people living in other countries.

##### How you organized, cleaned, reshaped
> Since our data is relatively small (with only four columns), we did not have to organize or reshape anything.  

##### How missing values are handled
> There are no missing values in the data.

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
> Through this analysis, it is evident that over time salmon size in the Pacific Northwest has decreased (please see size vs time page for an interactive graph and a detailed analysis).  Smaller size of Salmon means fewer eggs, thus decreasing the size of the whole salmon population in the Pacific Northwest. The main stakeholders are the Pacific Northwest residents for whom salmon is a large part of their diet, the fishermen, who lose profits from the decrease in total pounds of fish they catch, and the entire world who’s ecosystem is being affected by the change. There has to be a balance between catching enough salmon to eat or make a living, and leaving enough salmon to stop the decrease of the population. There is also a tension between those who put more emphasis on the world and the salmon’s health and those who have more of a monetary interest in selling the fish. 

> In search for the reason for the reduction in size, the researching team also analyzed the correlation between size & age and size and number of salmon being harvested. Through the data, researchers drew the conclusion that as age increases, size increases for salmon. However, due to monetary benefits salmon are being harvested more frequently and at younger ages – thus not allowing the salmon to mature fully and reach their proper size. By analyzing harvesting data, researchers noted that for some types of the salmon such as the Chinook and the Coho harvesting does not impact size. For other types of salmon such as the sock eye and pink an increase in harvesting can be correlated to a reduction in salmon size. 

> The researchers suggest laws for harvesting of some salmon – this would allow the salmon to grow their full size and not monetarily impact people (as they would be able to harvest other types of salmon). 


### Acknowledgements

> We would like to thank the _Alaska Department of Fish and Game_ for collecting the data sets! Without their work, this project would not have been possible.

### References
[State of Alaska's Salmon and People](https://knb.ecoinformatics.org/portals/SASAP/Topics#thedecliningsizeandageofsalmon)  
[PBS - Shrinking Salmon](https://www.pbs.org/wgbh/evolution/library/10/3/l_103_02.html)  
[Demographic changes in Chinook salmon across the Northeast Pacific Ocean](https://onlinelibrary.wiley.com/doi/full/10.1111/faf.12272)

### Appendix 1: Data Dictionary
**FIRST DATA SET: SIZE AND AGE**
* sampleDate: the date the observation was collected (character, interval)
* sampleYear: the year the observation was collected (integer, interval)
* Location: the river (Chilkat, Stikine, Taku, or Unuk) the sampled fish was collected from (character, nominal)
* Species: the species (chinook) of the sampled fish (character, nominal)
* Sex: the sex (male or female) of the sampled fish (character, nominal)
* Length: the length of the sampled fish in millimeters (double, ratio)
* cardNo: the card number where the sample was recorded (character, nominal)
* fishNum: the fish number on card where the sample was recorded (character, nominal)
* SASAP.Region: the SASAP region (Southeast) where the fish was sampled (character, nominal)
* District: the commercial fishing district the fish was sampled in (integer, nominal)
* Sub.District: the commercial fishing sub-district the fish was sampled in (integer, nominal)
* ASLProjectType: the project type (escapement) the sample came from (character, nominal)
* Fresh.Water.Age: the number of years the fish spent in fresh water before migrating to sea (character, interval)
* Salt.Water.Age: the number of years the fish spent in the ocean before returning to spawn (character, interval)
* subSystem: the sub-location where the fish was sampled (character, nominal)
* Source: the source (ADFG Southeast) of the data (character, nominal)

**SECOND DATA SET: HARVESTING**
* Year: the year of the observation (integer, interval)
* SpeciesCommon: the species (chinook, sockeye, coho, chum, and pink salmon) of the sampled fish (character, nominal)
* EstimatedExvesselValue: estimated revenue from sales in USD (double, ratio)
* NumberOfFish: the number of fish harvested (integer, ratio)
* Pounds: the pounds of fish harvested (integer, ratio)

### Appendix 2: Reflections

##### Aarushi Bhatnagar
> Through this project, I have developed a better understanding of research, data wrangling, and team work. At the beginning of the project, an issue we faced was finding the best data source. This helped me understand the importance of research before projects and in the future for similar projects I will spend more time and find the correct resources and datasets to ensure that the analysis can be properly developed. I also gained a better understanding of how to manipulate data using R; while the assignments in-class have been great learning experiences, this project gave me an opportunity to really understand the data and decide how to analyze and present it. I also liked working in a team. Although there were some merge issues, in general we were all able to work together and use our strengths to create a successful project. In future group projects, I would assign each team member a role, so that the responsibilities are more clearly outlined. Overall I think this project is a great culmination of all of our knowledge from the Technical Foundations of Informatics - it gave us a chance to explore the real world using the knowledge we learned in-class. 

##### Rebecca Klein
> Through this project, I learned a lot about data wrangling and what steps you must take in order to get the output you want. I also learned about how to work as a group and deal with merge conflicts. It was extremely satisfying once I was able to get the data where I wanted it, but the process was often frustrating. For example, one thing I needed to do was get a single data frame that had both the average lengths per year per river as well as the average length per year ignoring river. In the end, I had to create multiple data frames and join them together. It was also difficult finding the data sets needed to show the reasons for the reducing size of salmon. In the future, I would probably spend more time doing research and finding data sets so that I can develop a robust understanding of the problem. This project has helped me think about data and programming in a better way and will help me towards my goal of becoming a data scientist.

##### Nitidh Lamsam
> I have experienced some ups and downs throughout this project. Firstly, it was pretty easy for me to find a suitable data; there were many tables available online relating to this topic. However, I found it difficult to convert the age of the salmon because the table separates the fresh water age from the salt water age. When I was creating the widget, I thought it was when using the radio buttons. But after we decided to convert to checkboxes, I had a lot of trouble doing so. I did not know how to deal with a widget that returns a vector. Radio buttons only return one value but checkboxes return multiple values inside a vector. Therefore, I had to find a way to filter data from a given input vector. Lastly, there were multiple of times I had to deal with merging conflicts and I overcame that problem by searching on the internet to find solutions. Overall, I gained a lot of knowledge about data wrangling and data visualization from this project. 

##### Nahom Abi
> This was my favorite project throughout the course. I enjoyed working with Shiny; passing data between the server and the UI. In addition, redesigning the user interface using shiny dashboard was an enjoyable experience. I also learned how to deal with merge conflicts and coordinating the development process across team members. The challenging part of this project was learning CSS to build a custom theme for the shiny application. We were nearing the deadline so I had to ramp up quickly and deliver. In summary, this project has helped to bring together what I have learned this quarter about Markdown, R, Git, Shiny, and data wrangling and put it to use for a real-world scenario.

### Appendix 3: Use of Envisioning Cards
> We used the envisioning cards about stakeholders to fully understand everyone who might be impacted by the reduction in salmon size. We also saw through the envisioning cards how the different political stances could impact the problem situation. We also used the envisioning cards to clarify some of the strengths and weaknesses of our data sets.