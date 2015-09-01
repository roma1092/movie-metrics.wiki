# Results and Analysis

### The Shape of the Data

The data set under examination for this portion of the analysis consists of the production budget, gross revenue, and genre of 3029 films. This data set has been limited to include only films produced after 2000 and for which we have revenue data listed in US Dollars. 

Plots were constructed using the ggplot2 and scales packages in R. Tables were constructed using the stargazer package, also in R. 

The following is a scatter plot of the data displaying the gross revenue data as a function of production budget. The data points are color-coded based on genre.

![Scatter Plot](http://i.imgur.com/2mC26RT.png)

The eye test suggests a strong positive correlation between budget and genre, as expected.

The following is a box-and-whisker plot of this data subset with the films grouped into genres. Only genres for which we had at least 20 data points (n >= 20) are included in the plot. 

![Box-and-Whisker Plot](http://i.imgur.com/skTmeZ2.png)

The box plot shows a significant difference in gross revenue variance between the different genres, suggesting that the genre's role in determining revenue should be investigated further.  

### Preliminary Regression Analysis

We performed a simple linear regression of this data as a preliminary examination of the relationship between production budget and gross revenue. The following is a summary of the results.

<style type="text/css">
	table.tableizer-table {
	border: 1px solid #CCC; font-family: Arial, Helvetica, sans-serif;
	font-size: 12px;
} 
.tableizer-table td {
	padding: 4px;
	margin: 3px;
	border: 1px solid #ccc;
}
.tableizer-table th {
	background-color: #104E8B; 
	color: #FFF;
	font-weight: bold;
}
</style><table class="tableizer-table">
<tr class="tableizer-firstrow"><th></th></tr>

 <tr><td>budget</td><td>1.151***</td></tr>

 <tr><td>Constant</td><td>43,920.200</td></tr>

 <tr><td>Observations</td><td>3,029</td></tr>
 <tr><td>R2</td><td>0.396</td></tr>
 <tr><td>Adjusted R2</td><td>0.396</td></tr>
 <tr><td>Residual Std. Error</td><td>53,741,778.000 (df = 3027)</td></tr>
 <tr><td>F Statistic</td><td>1,986.319*** (df = 1; 3027)</td></tr>
 <tr><td>Note:</td><td>*p<0.1; **p<0.05; ***p<0.01</td></tr>
</table>
<br>

And a plot of the linear regression model:

![Simple Linear Regression Plot](http://i.imgur.com/OXCq7XO.png)

The analysis quantitatively corroborates the positive correlation between budget and gross revenue. 

The next step is to see what happens when the genre variable is thrown into the mix. Is the statistical relationship between budget and revenue consistent across all genres? The following are the results of the interaction regression with budget and genres as the independent variables. Again, only genres for which we had at least 20 data points are included. 

<style type="text/css">
	table.tableizer-table {
	border: 1px solid #CCC; font-family: Arial, Helvetica, sans-serif;
	font-size: 12px;
} 
.tableizer-table td {
	padding: 4px;
	margin: 3px;
	border: 1px solid #ccc;
}
.tableizer-table th {
	background-color: #104E8B; 
	color: #FFF;
	font-weight: bold;
}
<style type="text/css">
	table.tableizer-table {
	border: 1px solid #CCC; font-family: Arial, Helvetica, sans-serif;
	font-size: 12px;
} 
.tableizer-table td {
	padding: 4px;
	margin: 3px;
	border: 1px solid #ccc;
}
.tableizer-table th {
	background-color: #104E8B; 
	color: #FFF;
	font-weight: bold;
}
</style><table class="tableizer-table">
<tr class="tableizer-firstrow"><th>Genres <th>Gross Ticket Sales</th></th></tr>
 <tr><td>info.x.genresAdventure</td><td>2,552,956.000</td></tr>
 
 <tr><td>info.x.genresAnimation</td><td>21,009,825.000*</td></tr>

 <tr><td>info.x.genresBiography</td><td>422,705.000</td></tr>
 
 <tr><td>info.x.genresComedy</td><td>5,492,576.000</td></tr>

 <tr><td>info.x.genresCrime</td><td>1,708,231.000</td></tr>
 
 <tr><td>info.x.genresDocumentary</td><td>2,322,870.000</td></tr>

 <tr><td>info.x.genresDrama</td><td>5,383,426.000</td></tr>

 <tr><td>info.x.genresHorror</td><td>15,120,606.000**</td></tr>

 <tr><td>info.x.genresThriller</td><td>1,459,966.000</td></tr>
 
 <tr><td>&nbsp;</td></tr>
 <tr><th>Genre:Budget Interaction </th>       <th>Interaction Coefficients</th></tr>
<tr><td>budget</td><td>1.14*</td></tr>
 <tr><td>info.x.genresAdventure:budget</td><td>0.421***</td></tr>

 <tr><td>info.x.genresAnimation:budget</td><td>-0.294*</td></tr>
 
 <tr><td>info.x.genresBiography:budget</td><td>0.321</td></tr>

 <tr><td>info.x.genresComedy:budget</td><td>0.103</td></tr>

 <tr><td>info.x.genresCrime:budget</td><td>-0.106</td></tr>

 <tr><td>info.x.genresDocumentary:budget</td><td>2.943</td></tr>

 <tr><td>info.x.genresDrama:budget</td><td>-0.233**</td></tr>

 <tr><td>info.x.genresHorror:budget</td><td>-0.379</td></tr>

 <tr><td>info.x.genresThriller:budget</td><td>0.326</td></tr>
<tr><td>&nbsp;</td></tr>
<tr><th>Summary</th></tr>
 <tr><td>Constant</td><td>-4,026,556.000</td></tr>

 <tr><td>Observations</td><td>2,961</td></tr>
 <tr><td>R2</td><td>0.413</td></tr>
 <tr><td>Adjusted R2</td><td>0.409</td></tr>
 <tr><td>Residual Std. Error</td><td>53,571,586.000 (df = 2941)</td></tr>
 <tr><td>F Statistic</td><td>108.969*** (df = 19; 2941)</td></tr>
 <tr><td>Note:</td><td>*p<0.1; **p<0.05; ***p<0.01</td></tr>
</table>
<br>

And a plot of the model:

![Regression Plot with Interaction](http://i.imgur.com/jghVIJu.png)

The differences in the regression lines indicate that the relationship between budget and revenue is not consistent across genres. The discrepancies in slope suggest different predicted returns (gross revenue) on investment (production budget) based on genre. For instance, each dollar invested in the production budget of an adventure film yields $0.32 more dollars in gross revenue than it would if invested in a comedy film. 

This analysis is far from exhaustive. Further modeling is required to distill the variables that result in these genre discrepancies. Are adventure movies more profitable mostly due to the genre they're selling (i.e. "tentpole" adventure features simply draw bigger crowds than big-budget comedies), or does it have more to do with how the budget is allocated? 

Perhaps the key ingredient is the star power of the cast, and adventure films are more likely to entice A-list acting talent. Another possibility is that adventure films are more likely to be adaptations or continuations of already popular franchises, which gives them access to a pre-existing fanbase as well as mainstream name recognition. All of these possibilities will have to be explored in greater depth to draw meaningful insights towards the development of a sophisticated predictive model of gross revenue.   

For now, however, we have a useful overview of the role that genre plays in the equation. 