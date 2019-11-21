### Appendix: P2: Technical Report
**What Sparks Joy: Examining the Factors Behind Global Happiness**  
Codename: Utopia  

##### Team Members:
Rahul Prasad, Welson Nguyen, Geo Cabatingan, Pow Areepipatkul

##### Affiliation 
Info-201: Technical Foundations of Informatics <br>
The Information School <br>
University of Washington <br>
Autumn 2019 <br>

#### 1.0 Introduction  
##### 1.1 Problem Situation
The mood of citizens in various countries and civilizations may say a lot about its own productivity and accomplishments. In a study done by the University of Warwick, found happy people led to an increase of 12% productivity (New Study Shows We Work Harder When We Are Happy, 2014). Happiness plays a major effect in everyone’s life that echoes down to larger communities. Large entities such as communities, organizations, or even governments are all indirect stakeholders affected indirectly by the mood of the people they govern or help. Every Individual becomes a direct stakeholder of their own happiness. When societies forget to push for happiness, tensions between entities and individuals increases. Sudden increase in workload and personal responsibility are common factors that are placed upon individuals in hope to increase personal betterment. However, this may result into a decrease in happiness. Low levels of happiness may encourage low levels of productivity or in a worst-case scenario, suicide. There have been many works and organizations that fights suicide and depression such as the American Foundation for Suicide Prevention and easier access to councilors and medical care. We wanted to instead, see how to maintain an individual’s happiness before it falls into lower levels. Motivated by the people we encounter every day; it comes to no surprise why we would care to research happiness. 

##### 1.2 What Is the Problem
We would like to see what factors matter most/least to a country’s overall happiness (magnitude-wise). Are there any trends based on the region the country belongs to, more specifically, is there a correlation between region and happiness score? Are certain regions more happy than other regions? How much do factors like economy and family play a role towards the happiness score? We will aim to address these questions and present any findings that stand out.

##### 1.3 Why Does it Matter
Happiness, by its very nature, is a subjective feeling. While this can make it hard to isolate what makes a particular individual happy, our hope is that by analyzing large trends across larger sample sizes, we will discover common factors that influence happiness. Understanding what makes us happy will allow us to make more conscious decisions to improve our future happiness and overall well-being.

##### 1.4 How Will it be Addressed
We will address the issue of happiness trends between different countries by assessing a multitude of common societal factors such as freedom, government trust, or GDP and analyzing how those factors correlate to overall happiness for respondents in their respective countries. As we can see in the yearly datasets, each country’s respondents place different impact on each happiness variable and assessing them individually can help us determine what exactly makes these respondents happy. To do this, we hope to visualize our data into heatmaps to show geographic trends and scatterplots to easily compare between countries. This visualization will be geared toward everyone to give a small insight of a larger picture.  

#### 2.0 Research Questions
**1.** What are the two most impactful features that contribute to a country’s happiness?

**2.** What are the current happiness score trends (increase/decrease in score) for each region between 2015 and 2017?


#### 3.0 The Data Sets
The Data sets used is part of the World Happiness Report collected and prepared by the United Nations. To celebrate international day of happiness, the United Nations observed reporting and measured various country’s happiness levels. We then taken the data sets from Kaggle.com to simplify organization as it provided various years of measures. In this data set, it contains twelve variables from generosity level to GDP. Each variable is averaged from thousands of observations that is then grouped into a country. This results into a mini “description” of countries and their ranking in the Word Happiness Report. With each grouped observation led into only a description of 155 countries. This leads into a weakness of the data set. With only 155 reported countries, there are approximately 195 countries in the world. Countries without reporting are places without the influences of the United Nations or lacked in n samples. Since most of the data is grouped and averaged, there was not much data wrangling necessary to implement into our visualization. 

#### 4.0 Information Visualizations
To highlight features and patterns related to something subjective as a country’s happiness, we wanted to give a visual that is highly interactive that gives user a better insight in a country’s happiness. A heatmap is one approach, that may empower users to discover any geographical trends. To look for these trends, we also implemented a scatterplot that describes the differences between country’s happiness and their own personal trend. By utilizing the heatmap and scatterplot, we can find the two impactful features that may affect a countries happiness level while simultaneously comparing trends. 

#### 5.0 Technical Description
The data we're working with is stored in a csv file in a folder called "data" in our repository, which we unpack using libraries such as dplyr to help us manipulate and efficiently understand the data.

Our Shiny application is broken into two files, a file for the server and a file for the user-interface. This helps us split the tasks evenly and make the file length shorter, minimizing clutter. With statistical analysis, we hope to answer questions such as "How much does family play a role in global happiness?" and "Which regions focus more on GDP compared to others in relation to happiness?" We will use the library called "ggplot" to help us answer these questions with these tools. A scatterplot and a heat map will be the primary visualization tools, while we will highlight key elements from our findings using a table that will show global statistics in a meaningful fashion.

#### 6.0 Conclusion
One of the biggest strengths of the project was our ability to analyze and interpret the data given. The ability to think critically play a huge role in using the data in a way that was meaningful and encouraging to further development. However, since that data is at such a high-level observation it cannot be analyzed down and implemented to an individual instead only at best the regional level.  This leads into future work that has the potential to find trends and patterns personalized towards the individual. 

#### 7.0 References
 “New Study Shows We Work Harder When We Are Happy.” Warwick, University of WarWick, 21 Mar. 2014, https://warwick.ac.uk/newsandevents/pressreleases/new_study_shows/.

**Link to Data Sets:**  
https://www.kaggle.com/unsdsn/world-happiness?fbclid=IwAR31xIt6p8pRTbJdSqanFS3FIwHYqwe0XN6QgBJj3Tp8_CKDDgxXMWGdFrI

#### Appendix 1: Data Dictionary
| Variable Name       | Description           | Data Type    | Measurement Type    | 
| ------------------- |:---------------------:| ------------:| -------------------:|
| Country             | The geographic location of the observation| Qualitative | Nominal   |
| Happiness Rank      | The rank of a country’s happiness based on the Happiness Score Variable | Quantitative | Ordinal   |
| Happiness Score     | A metric measure by asking people 0-10 how happy they are that is then average to describe their attached country     |    Quantitative | Interval   |
| Whisker High       | A form of comparison in rank placement in the upper echelon         | Quantitative  | Interval   |
| Whisker Low      | A form of comparison in rank placement in the lower echelon| Quantitative | Interval   |
| Economy GDP      | The amount of productivity in capital that affected happiness     |  Quantitative | Interval   |
| Family| Amount of birthrate per family averaged that affected happiness   |  Quantitative | Interval   |
| Health Life Expectancy       | Averaged life expectancy that affected happiness| Quantitative | Interval   |
| Freedom    | Amount of freedom that affected happiness score| Quantitative| Interval   |
| Generosity      | Amount of generosity that affected happiness score|   Quantitative | Interval   |
| Trust in Government | Amount of trust that affected happiness score    |    Quantitative | Interval   |
| Dystopia Residual    | Happiness score add with factors that are unexplained | Quantitative | Interval   |

#### Appendix 2: Reflections

**Rahul Prasad**: We are still working diligently on the project, and thus there has not been too much time to reflect on what I have learned from it yet. I am excited to analyze the data fully and see what correlations we can uncover between factors like "Family" and "Freedom" and overall happiness. Part of what makes this project so exciting is that there are no explicit deliverables or project specifications, which allows us as a team to decide what information we want to explore, and what takeaways we think are important to share with others. I love that all the information we are using is available to the public because I think it is important that the research we conduct is easily replicable by others in order to enhance its validity.

**Geo Cabatingan**: In this project so far, I worked a lot on troubleshooting our application’s graphs, more specifically working with how to properly read the data and define the columns so that the plots would display our csv correctly with the correct axes. I found it frustrating that while troubleshooting different areas, I would run into the same issues over and over again, caused by changes I had made in different lines of my code. Next time, I would definitely troubleshoot our code section by section, and make sure that each part works as intended before troubleshooting a different area. It was very frustrating to fix a certain area of our graph, and then running into issues that wouldn’t even allow Shiny to open. Moving forward, I felt as if this project helped me to pay more attention to certain details with code as well as how to be more creative with using different functions and parameters to make our application be more appealing and organized.

**Pow Areepipatkul**: This project has allowed me to pursue my interest in the both Computer Science and Data Science fields, while allowing me to do my own learning through websites such as StackOverflow and utilize the online resources to learn more about data science. I am happy with the work we've done so far and it is exciting to uncover correlations between happiness and factors such as GDP. The part I love the most about this project is that we're allowed to explore the datasets that we want to explore, and that we're not confined to complete instruction-based tasks. Using GitHub and working with my group members can also help me build practical skills for the real industry. I've always seen myself as a coder and thinker at the same time, and my role in the team has allowed me to excel in these areas that I'm strongest at. For the future, I would want us to keep communicating as well as we've been and hopefully we can compile a meaningful research together.

**Welson Nguyen**: It feels a bit early to really encompass what I have developed personally as the project is still being developed for its final stages. However, I am satisfied with the data analyzation portion of the project. It can become rewarding to find patterns and trends in a subject that is subjective as this one. At times working on the project can be tough, since the skills involved are out of the comfort zone, but it has so far been a great real-world practice in team collaborative thinking. This project has given me practice in my critical thinking when analyzing data to find trends and relationships between certain variables. This becomes even more exciting when further coding will soon be used to implement our understanding of the data set. As time moves further, I aim to improve my skill in coding and analytical/critical thinking within this project to present a more presentable final visualization report.

#### Appendix 3: Use of Envisioning Cards  

Envisioning cards were mainly used to push our critical thinking to find trends on data and how it could imply certain meanings. Envisioning cards were also used to push through discussion when writing the technical report. 