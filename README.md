# Assignment 4: Exploratory Data Analysis of bikeshare rides

Capital Bikeshare is Washington DC's official bikesharing program. Cyclists can rent a bike for a short period of time, and then leave the bike at their destination. (Many cities have similar programs.)

One thing to note about Capital Bikeshare is that all bike rides need to start and end from a docking station like the one in this picture.

![A Capital Bikeshare station](Capital-Bikeshare-Arlington-County.jpg)

In this assignment we will explore this dataset and try to discover interesting patterns in the data.


## About the data

This dataset represents all Capital Bikeshare trips over a 1 week period from Monday July 11 2022 to Sunday July 17 2022. The dataset was downloaded from the Capital Bikeshare website. Any trips longer that 6 hours (21,600 seconds) have been removed from the dataset.

The dataset is stored in an R variable called `bikeshare` that will be loaded when you run the set-up chunk in your answer file.

Each row in this dataset represents an individual bicycle trip. A description of the columns (variables) is in the table below:

| variable              | description |
| ------------------    | ----------- |
| `ride_id`             | A unique ID assigned to each trip. |
| `rideable_type`       | The type of bike that was ridden, e.g. a traditional bicycle or an electric bike|
| `started_at`          | The date and time that the trip started. |
| `ended_at`            | The date and time that the trip ended. |
| `start_station_name`  | The docking station where the bike was collected from when the trip began. |
| `start_station_id`    | A unique ID of the starting station. |
| `end_station_name`    | The docking station where the bike was returned when the trip was complete. |
| `end_station_id`      | A unique ID fro the ending station. |
| `start_lat`           | The latitude where the trip started. |
| `start_lng`           | The longitude where the trip started. |
| `end_lat`             | The latitude where the trip ended.|
| `end_lng`             | The longitude where the trip ended. |
| `member_casual`       | Whether the trip was taken by a member (who pays a subscription fee) or a casual user who rents bikes by time each trip. |


## Tips and Reminders

* Big tables will overflow the page in this (and future) assignments. Make sure you reduce the size of any tables you print in your PDF to fit within the width of a page, and not to be longer than ~1 page (but it is OK if a smaller table wraps over two pages).

  * You can use the `select()` function to reduce the number of columns, and the `head()` function to show just the first 6 rows.

* You should use the `labs()` function to add appropriate titles and axis labels to all your plots in this (and future) assignments. The syntax for doing this is:

  ```r
  ggplot(...) +
    geom_FUNCTION(...) +
    labs(
      x = "Custom x-axis label",
      y = "Custom y-axis label",
      title = "Custom title"
      )
  ```
  
  You should rename the axis labels to clearly indicate the variable and units being plotted (sometimes the default may be fine, but not always). The title should succinctly summarize the graph for a reader, e.g. "Histogram of global fertility" or "Plot of distance vs. time traveled".

* If you don't remember how to use a function, you can look up its help page in RStudio by typing `??function_name` in the *Console* (or by Googling the function!)

* Remember to commit your work after each question.



## Exercises


1. Open the `eda.Rmd` file in RStudio and run the set-up chunk to load the required packages and dataset.

    A good first step when working with a new dataset is to look at the actual dataset.
  
    Take a look at the `bikeshare` dataset (e.g. by running `View(bikeshare)` in the *Console*) and answer the following questions:
  
    i. Identify two continuous variables in this dataset.
  
    ii. Identify two categorical variables in this dataset.
    
    iii. What does each row in the dataset represent?
    
    Save your answer file, and commit your changes with an appropriate commit message.

2. We have columns in the dataset that record the start and end time of each trip. We might be interested in exploring the question:

    > How long are Capital Bikeshare trips?
    
    To do this we will need to calculate the duration of each trip, which we will store in a new column in the dataframe. The duration of each trip is the end time *minus* the start time.
    
    Use the `mutate()` function to calculate the trip duration. To get started, you can add this code template to a new code chunk in your answer file:
    
    ```r
    bikeshare <- bikeshare %>%
      mutate(
        duration = ...
      )
    ```
    
    You will need to replace the ellipsis `...` with the calculation of the end time column minus the start time column.
    
    (The calculated duration will automatically be in seconds, which is fine.)
    
    When you are finished, commit your work.
    
    > Note that we are saving the output of `mutate()` back to our original `bikeshare` dataframe. This will overwrite the original data stored in that variable. However, because the output of `mutate()` includes everything that was in the original dataframe plus the new `duration` column, we are not losing any data by overwriting `bikeshare`.
    >
    > If you are using a function that would drop some of the original data (e.g. `select()`, `filter()`, or `summarize()`) then you would probably want to assign the output of the function to a new variable.

3. Now that we have a `duration` column in our `bikeshare` dataframe, we can visualize the variation within that variable (i.e. its distribution).

    First, let's visualize the distribution with a histogram.
    
    Copy this code template into a new code chunk in your answer file, and fill in the blanks to create a histogram of the `duration` variable from the `bikeshare` dataframe.
      
    ```r
    bikeshare %>%
      ggplot() +
      geom_histogram(mapping = aes(x = ...)) +
      labs(title = "...", x = "...")
    ```
    
    (The default number of bins, 30, is fine in this case.)
    
    Remember to add a title and x-axis latbel with the `labs()` function. (The default y-axis label of "count" is fine for a histogram.)
    
    Describe the shape of your histogram. (Note that the `duration` variable is measured in seconds.)
        
4. Next, let's create an alternative visualization of the distribution of ride lengths by creating a **box plot** of the `duration` variable using `ggplot()` plus an appropriate geom function.
    
    In real life you will not always be provided with an interactive tutorial for the programming problem you are trying to solve, and so you would need to search for help on the internet. In this class you are welcome to use the internet for help and suggestions with your code - however **you are required to cite any websites that you adapt code from**.
    
    Let's use the internet to help us create a box plot, following the advice below:
        
    * *Step 1:* Search the internet for a way to create a boxplot. For example, [using Google](https://letmegooglethat.com/?q=how+to+create+a+boxplot).
    
    * *Step 2:* You may find that you need to modify your search query to be more specific to *how* you wish to create a box plot. For example, not only do we need to create a boxplot with R, we also want to use the `ggplot2` package. Try modifying your search to something like: *"how to create a boxplot with ggplot in R"* and see if you get better results.
    
    * *Step 3:* Find a website in your search results that contains some advice or code template on how to create a box plot with `ggplot2`. (Hint: your code will need to contain the `ggplot()` function and a `geom_...()` function.)
    
    * *Step 4:* Using the website(s) that is most helpful to you, add the code for a box plot to your answer file. Remember that we are visualizing the `duration` column from the `bikeshare` dataframe.
    
    * *Step 5:* Since we have used code from the internet, you will need to a citation to each website you used below the code chunk. We do not have a required citation format in this class, but at a bare minimum you need to provide the URL of the web page that you used. An explanation of how you used it is also appreciated. For example you could modify this example citation in your own RMarkdown file:
    
      ```md
      Box plot code was adapted from [https://www.example.com/how-to-make-a-boxplot/](https://www.example.com/how-to-make-a-boxplot/).
      ```
      
      which should look something like this when knitted to a PDF:
      
      > Box plot code was adapted from [https://www.example.com/how-to-make-a-boxplot/](https://www.example.com/how-to-make-a-boxplot/).
      
    Make sure that you also add a title and an appropriate axis label using the `labs()` function.
    
    Then describe the center and skewness that you see in the boxplot. Is this similar to the histogram, or markedly different? Is there anything that the boxplot shows that you could not see in the histogram?
    
    (When you have finished this exercise, your answer should contain: the code for the box plot, at least one citation to a website, and the written answers to the questions in the previous paragraph.) When you have finished this exercise, commit your work.


5. In this exercise we will visualize the `duration` column in a third way: with a violin plot. We are going to use an AI tool (ChatGPT) to help us do so.

   > You are not expected to use AI tools in this class. However, they are also not prohibited, as long as they are used responsibly in accordance with the guidelines in the syllabus.
    
   Do not use your own ChatGPT account for this exercise. Instead follow along with this example "conversation" that we have created for you, which can be found at this link (no login required): [https://chat.openai.com/share/12e3c048-3b36-4c98-b191-d00313dea219](https://chat.openai.com/share/12e3c048-3b36-4c98-b191-d00313dea219)
    
   1. The first prompt we supplied to ChatGPT asked: "What ggplot function creates a violin plot in R?"
    
      The answer tells us that we will need to use the `geom_violin()` function (which is correct!) and it gives us some example code. However, the example code is not as helpful as we might like:
  
      * We don't need the `library(ggplot2)` line because we already loaded the `ggplot2` library in the set-up code chunk when we loaded the tidyverse.
  
      * The AI code also creates an entire dataframe for its example (which, again, we don't need).
  
      * The AI code also includes lots of *code comments* (the lines that begin with `#`), which will be ignored when the code is run. You should **not** use code comments in this class. Instead, write any description of your code as regular text outside of your code chunk.
    
      Unfortunately the example code plots two columns in the example violin plot! We only have one columns (`duration`). It also plots its continuous variable (`value`) on the y-axis (which means the violin would be vertical instead of horizontal).
     
      We have provided a second prompt to ChatGPT asking it to modify the example code: "How would I modify this code if I wanted a continuous variable on the x-axis and had no categorical variable for the other axis?"
     
      Using the violin plot code in the second code chunk as an example (i.e. the three lines of code below the code comment that says `# Create a violin plot`), create your own violin plot by replacing the continuous variable in the example with `duration`. (Do not switch around any of the other arguments from the example, or add/remove any other functions to the example. Do not include any of the other lines of code or code comments.)
     
      Either above or below your graph's code chunk, and add note that AI was used for this exercise. For example, `"ChatGPT was asked to generate example violin plot code that was modified for this exercise"`.
     
      Note:
    
      * We have essentially used ChatGPT like Google to generate examples. This is an allowed use of ChatGPT in this class.
     
      * We did **not** ask ChatGPT to answer the question for us. That would not be allowed under the class's AI policy (see the syllabus for more details). Examples of **banned** uses of ChatGPT:
     
        * Asking ChatGPT to create a violin plot of the `bikeshare` dataframe with the `duration` column on the x-axis. (Because if it would be an honor code violation to ask another person this question, it is also an honor code violation to ask ChatGPT.)
       
        * Copying-and-pasting some or all of the exercise instructions into ChatGPT.
       
   2. Unfortunately, there is a big problem with the violin plot code that ChatGPT gave us: the violin is still vertical, not horizontal!
        
      In other words, ChatGPT generated incorrect code that did not actually do what we asked it.
        
      (In fact, the second code example contains other errors that would give an error if you tried to run the whole thing...)
        
      This is a common problem with ChatGPT, and is why we recommend using the interactive tutorials and textbook to help you complete the assignments instead of ChatGPT (because those examples will be correct).
        
      * ChatGPT just guesses likely sequences of words for its responses. It does not run the code, or have any concept of what it is doing or whether its answer is *true*. (Put another way, artificial "intelligence" is not intelligent in any human sense of the word.)
        
      * The only way that you can effectively use an AI tool like ChatGPT is by *already knowing how to do the thing that you're asking it to do!* Because the its responses might be wrong, you don't want to ask it to do something that you can't judge the correctness of. (It's most beneficial use in programming is generating code to solve a problem that you already mostly know how to solve to save you having to type that code out yourself.)
    
      Let's fix the ChatGPT code to give us the graph we want. Copy your code chunk from part (i) of this exercise, and switch around the `x` and the `y` arguments inside the `aes()` function. (If run into any errors, refer back to the interactive tutorial/textbook for a correct example.)
        
      Also, replace the `xlab()` function with the `labs()` function that we prefer to use instead, and give the graph a title and an appropriate x-axis label.
        
      (You do not need to write that you used AI for this code chunk, since we copied code from a previous exercise.)
        
      Below your graph, write a description of the shape and center of your violin plot. Compare these with the histogram and box plot from the previous exercises: do the three graphs show the same general shape and center of the `duration` variable, or do they show a radically different distribution?
        
      When you have completed this exercise, commit your work.
        
      > ### Summary on AI tools
      >
      > As a reminder, **you are not expected or even encouraged to use ChatGPT in this class**. This class is designed to be completed without these tools. Students who have used AI in the past have usually written worse code, and/or been referred to the Office of Academic Integrity with honor code violations that go on their permanent academic record at GMU. However if, despite these warnings, you wish to use AI tools in this class, then please do so responsibly in the manner that you have learned in this exercise and following the guidelines in the syllabus.
      > 
      > Also note, that at the end of this (and every following) assignment, you will need to submit a the text of any conversations with AI tools that you used.

6. Let's add another column to our dataframe. This time, we want to calculate the distance traveled on each ride.

    Unfortunately we don't know the exact route that each ride took. Instead we only know the start and end point. Thus the best we can do is do calculate the distance between those two points, which we can think of as the *minimum distance* that the ride could possibly have been.
    
    You might think that we could calculate this distance as the hypotenuse of a triangle. However, that assumes that the Earth is flat! Since the Earth's surface is curved, the calculation is a little bit more complicated. We will use the "haversine formula" to calculate this distance. Fortunately there is a function called `distHaversine()` that will calculate this for us.
    
    Starting with this code template, replace the two ellipses to:
    
    * pipe the `bikeshare` dataframe to the mutate()` function and,
    * assign output dataframe back to the `bikeshare` variable.
    
    ```r
    ... <- ... %>%
      mutate(
        min_distance = distHaversine(
          cbind(start_lng, start_lat), 
          cbind(end_lng, end_lat)
          )
      )
    ```
    
    (The calculated distances in the `min_distance` column will be in meters.)
    
    When you have finished, commit your work.

7. Create a histogram, a box plot, and a violin plot (as three separate graphs) of the `min_distance` variable that you calculated in the previous exercise (i.e. just like you did for the `duration` column in previous exercises).

    Remember to add appropriate titles and axis labels to each graph using the `labs()` function.

    Decribe the shape and center of the distribution that you see in these plots.
    
    When you have finished, commit your work.


8. So far we have looked at the variation within a single variable. Now let us consider the *covariation between variables*.

    i. When you have two continuous variables like `duration` and `min_distance`, your first visualization of the covariation should almost always be a scatter plot.
    
      Create a scatter plot showing the covariation between `min_distance` (on the y-axis) vs `duration` (on the x-axis). This code template should get you started:
      
      ```r
      bikeshare %>%
        ggplot() +
        geom_point(...) +
        labs(
          title = "...",
          x = "...",
          y = "..."
        )
      ```
        
    ii. The scatter plot from part (i) illustrates a problem that can occur when we have a lot of points - they can form an opaque blob!
    
      One solution to this is to make the points transparent. Then more densely populated parts of the graph will be darker.
      
      Copy your code from part (i) and add this argument to the `geom_point()` function: `alpha = 0.01`
      
      > `alpha` controls the opacity of a geometry in a plot. 1 means completely opaque, whereas 0 means completely transparent. By using an alpha of 0.01 in our scatter plot, we are making the points *almost* completely transparent.
    
    iii. Although we are able to see a little more pattern when the points are transparent, we are still getting a dense blob in the lower left forner of the graph.
    
      When this happens, we can try creating a 2-dimensional histogram (since we have two variables). Since both of the graph's axes are already occupied with variables, we will represent the counts in each bin with color instead of height.
      
      Take the code from part (i) and change the `geom_point()` function to `geom_bin2d()`.
      
      (All the parameters of the geom function should stay the same.)
      
      > Each square in the heatmap represents a 2-D bin (like the 1-D bins in a histogram). The color indicates how many observations (i.e. rides) are in that bin.
    
    iv. Unfortunately we are still not seing clear trends in our heatmap, because a few squares have extremely high counts, and so force all the other squares to be colored similarly.
    
      In other words a few bins are extreme outliers, and all compress the rest of the variation.
      
      When this occurs, we can often rescale the variable. A common way to rescale an extremely skewed variable is to plot it's logarithm.
      
      In our heatmap we can do this by adding a function called `scale_fill_viridis_c()` to the end of our graph code.
      
      Copy your heatmap code from part (iii) and add the `scale_fill_viridis_c()` function as in this template (note the argument to the function):
      
      ```r
      bikeshare %>%
        ggplot() +
        geom_bin2d(...) +
        labs(...) +
        scale_fill_viridis_c(trans = "log")
      ```
    
      Now we can see more patterns in the data:
      
      * In particular we can see a diagonal band with lots of rides. This pattern might be clearer if we knew the true distance that each rider travelled, rather than just the minimum distance.
      
      * We can also see that there are a lot of rides with higher durations but low distances between the start and end point. We might wonder why this is? Are people very slow? Did they take a circuitous route? Or perhaps they did a round-trip and ended where they started? (These are just examples of questions that a graph raise - but you *don't* need to answer these questions in your answer file.)

    When you have finshed this exercise, commit your work.

9. It is often helpful to calculate summary statistics for variables that we are interested in.

    i. Let's get started by calculating summary statistics for the `duration` variable. You should calculate the mean, median, standard_deviation, minimum, and maximum. A template is given below:
    
      ```r
      bikeshare %>%
        summarize(
            mean = mean(duration),
            median = median(duration),
            ...
        )
      ```
      
      You will need to pass the remaining summary functions as arguments to `summarize()`. These are: `sd()`, `min()`, and `max()`.
      
      Why is the mean bike ride longer than the median? (Hint: think back to your distrbution plots from exercise 3)
        
    ii. Summary statistics are especially useful for calculating statistics for sub-groups.
    
      For example, we might hypothesize that members would take longer rides than casual users.
  
      We can calculate summary statistics for both of these groups by piping the dataset through the `group_by()` function.
      
      Create a new code chunk to calculate the same summary statistics as you did in part (i), but this time group by the `member_casual` variable first. For example:
      
      ```r
      bikeshare %>%
        group_by(...) %>%
        summarize(
            mean = mean(duration),
            median = median(duration),
            ...
        )
      ```
      
      Use your result to answer these questions:
        
      * Which group of bike riders has the longest average ride length? 
      * Is this what you would expect?
    
    iii. We can also calculate summary statistics of a categorical variable. However, since we cannot calculate the mean of categories, the only statistic we can typically calculate is the count of observations in each category. To do this, we would use the `n()` function inside the `summarize()` function.
    
      For example, let's calculate the number of rides taken by members vs. casual users.
      
      To do this, use this code template, and make sure to group by the `member_casual` variable.
      
      ```r
      bikeshare %>%
        group_by(...) %>%
        summarize(
          n = n()
        )
      ```
      
      Using your result, answer: Which group of riders had the most rides?
    
    When you have finished this exercise, commit your work.
    
10. To visualize covariation when one variable is categorical, we typically need to break our graph down into multiple colors or facets (sub plots).

    i. In the previous exercise, we found a slight difference in the number of rides taken by members vs casual users.
    
      To investigate this, create a histogram of the `duration` variable again, but this time split the histogram's bins into multiple colors based on the categorical `member_casual` column. To do this, start with your code from Ex. 3(i), and add the following arguments:
      
      * Add the `fill = member_casual` argument to the `aes()` function. ()
      * Add the `bins = 20` argument to the `geom_histogram()` function.
      * Add the `alpha = 0.3` argument to the `geom_histogram()` function.
      * Add the `position = "identity"` argument to the `geom_histogram()` function.
      
      Note that the `fill` parameter sets the color (*filling* the inside of the bins), `alpha` makes the bins transparent, and `position` forces the colored bins to overlap rather than being stacked on top of each other (we always want to overlap our bins so that they all start from the x-axis because this makes it easy to see which are the highest). You can try temporarily removing each of these parameters one at a time to see their effect.
      
      Using your graph, what can you tell about how ride duration covaries with rider type? (Think about which rider type is more common at short vs long ride lengths.)
      
      > __Sidenote: parameters of *geom* functions vs. `aes()`__
      >
      > We had to supply `fill` as a parameter of the `aes()` function because we are creating an aesthetic mapping from the `member_casual` column to the color of the graph. Whenever we want to change something about the graph based on a column in the dataset, the argument is passed to the `aes()` function.
      >
      > However, the values `20`, `0.3`, and `"identity"` are pieces of data rather than columns in the dataset, so we passed these as arguments to parameters of the geom function.
        
    ii. It is hard to break a histogram down by color if we have more than two categories, because it becomes hard to tell the overlapping colors apart (it basically becomes a grey mess). However, boxplots and violin plots are ideal for plotting the covariation between a coontinuous and a categorical variable.
    
      Copy your violin plot code from Exercise 5 and change the `y = ''` argument to `y = member_casual`.
      
      Make sure to add an appropriate y-axis label.
      
      You should end up with a violin plot with two violins!
    
    iii. We can also split *any* ggplot graph into *facets*.
    
      To do this we add either the `facet_wrap()` or `facet_grid()` function to the end of our ggplot graph code, i.e `ggplot() + geom_*FUNCTION*() + facet_wrap()`.
      
      Let's take the code for our heatmap from Exercise 8(iv) and add it to a new code chunk. Then  facet over the `member_casual` column by adding add the `facet_wrap()` function to the graph code after the existing `scale_fill_viridis_c()` like this:
      
      ```r
      ... +
        scale_fill_viridis_c(trans = "log") +
        facet_wrap( ~ member_casual)
      ```
      
      Write a sentence or two describing the differences you see in the number of longer duration but low minimum distance rides between the two types of rider.
    
    When you have completed this exercise, commit your work.
        

11. Your go! Create a new graph exploring this dataset, and write a paragraph interpreting any patterns that you see.

    A few tips:
    
    * Try a few different graphs before settling on one that you think is impressive or informative. EDA is not an exact science, and we often have to play around with different graphs to find the one that works best. Use the "What graph" guide to give you some ideas.
    
    * You might want to refer to the ["What graph?"][what-graph] cheatsheet.
    
    * When interpreting the graph, think about both:
    
        * the statistical pattern in the data (centrality, modality, variance, covariance, density, etc.)
        * but also what those patterns mean for the actual world around us. After all, that's the whole reason for doing these analyses in the first place!
        
    * You are welcome to wrangle or transform the dataset before creating your visualization. For example, you could use `mutate()` to create a new column that holds the day of the week (i.e. Monday, Tuesday, etc.), and then facet over that to explore how patterns in bike rides change over the week. If you want to do something fun that we haven't covered here, look in the cheatsheets below, or Google it (e.g. "R mutate convert date to day of week"), or reach out to your instructor and STARS and we will help you.
    
    Once you are happy with your visualization, commit your work.
    
## Completing the Academic Integrity statement

At the end of the assignment is a section for an academic integrity statement. Here you are required to state whether you used any AI tools to help complete the assignment. If you did use AI tools, then you will also need to submit a transcript of the conversation(s).

Since we used ChatGPT in Exercise 5, we should include a statement like this:

> ChatGPT was used to help complete this assignment in accordance with the AI policies in the syllabus. A full transcript of my entire conversation can be found at [https://chat.openai.com/share/12e3c048-3b36-4c98-b191-d00313dea219](https://chat.openai.com/share/12e3c048-3b36-4c98-b191-d00313dea219)

* If you engaged in multiple separate conversations, you would need to add a transcript for each (ChatGPT has a share button at the top right corner of a conversation, which can be used to generate such a link).

* If you are unable to generate a share-able link for some reason, then you will need to submit the entire conversation to Blackboard as a PDF in addition to the PDF of your assignment.

Each transcript needs to be complete, and view-able by us. Failure to do supply a complete transcript, or to disclose the use of AI will be treated as an honor code violation.

In future assignments, if you do not use AI, you can just include a statement that says so, e.g.

> I did not use AI tools to complete this assignment.

## How to submit

To submit your assignment, follow the two steps below.
Your assignment will be graded for credit **after** you've completed both steps!

1.  Save, commit, and push your completed R Markdown file so that everything is synchronized to GitHub.
    If you do this right, then you will be able to view your completed file on the GitHub website.

2.  Knit your R Markdown document to the PDF format, export (download) the PDF file from RStudio Server, and then upload it to *Assignment 4* posting on Blackboard. 

    If you are submitting an AI conversation as a separate file (instead of as a link) then you will also need to upload that to Blackboard at this stage.

## Cheatsheets

You are encouraged to review and keep the following cheatsheets handy while working on this assignment:

*   [What graph should I make?][what-graph]

*   [Data wrangling cheatsheet (`dplyr` package)][dplyr-cheatsheet]

*   [Data visualization cheatsheet (`ggplot2` package)][ggplot2-cheatsheet]

*   [RStudio cheatsheet][rstudio-cheatsheet]

*   [R Markdown cheatsheet][rmarkdown-cheatsheet]

*   [R Markdown reference][rmarkdown-reference]

[what-graph]:           https://drive.google.com/file/d/1zsedQ9kHFtxhFE3R99PQ1a_yTTamJu3e/view?usp=sharing
[dplyr-cheatsheet]:     https://gmuedu-my.sharepoint.com/:b:/g/personal/dwhite34_gmu_edu/ESQlogUDLfpNiXc3cD40crwBz0C0zfESw-6jRwTrHT4UBA?e=bQKhzS
[ggplot2-cheatsheet]:   https://gmuedu-my.sharepoint.com/:b:/g/personal/dwhite34_gmu_edu/ESLxplzb1sdLszfqs3208G0BdScfSbNqrikzJ1pIKczsFw?e=cwYcjM
[rstudio-cheatsheet]:   https://gmuedu-my.sharepoint.com/:b:/g/personal/dwhite34_gmu_edu/EVAQYYLorhxPh49NdlZV4KgBNNBQHRdJNthHK0ZuID8_Gw?e=dfzJPt
[rmarkdown-reference]:  https://gmuedu-my.sharepoint.com/:b:/g/personal/dwhite34_gmu_edu/Ed4VQ0-6mEhBp2IkjIdGDK0BwaR9BDzEnpnVyyxDn_gasg?e=1eLHsa
[rmarkdown-cheatsheet]: https://gmuedu-my.sharepoint.com/:b:/g/personal/dwhite34_gmu_edu/ETKKUWqePhRJv-VvAOsg4F4BPte7yKfQJKyyr1gNMg46yQ?e=hJPHXV

