# Analytics Inventory

Data used: US state per-capita income from 1969-2017

Packages required for analysis:

**%matplotlib** inline

import seaborn

import pandas

import geopandas

import pysal

import numpy

import mapclassify

import matplotlib.pyplot **as** plt

from pylab import rcParams

Code to read in the dataset:

gdf **=** geopandas**.**read\_file(\'dataset\')

Important note about inequality:

In general terms, measures of inequality focus on the dispersion present
in an income distribution. In the case of regional, or spatial,
inequality the distributions are defined on average or per-capita
incomes for a spatial unit, such as a county, census tract, or region.
For the US counties, we can visualize the distribution of per capita
incomes for the first year in the sample as follows:

How to view the distribution of the data:

import seaborn **as** sns

sns**.**set()

sns**.**distplot(pci\_df\[\'1969\'\]) \#pci was a variable created for
per capita income, the goal of this code is to see how per capita income
looked in the first year

incorporating a choropleth map in order to look at the spatial
distribution

from pysal.viz import mapclassify

pci\_1969 **=** pci\_df\[\'1969\'\]

q5\_1969 **=** mapclassify**.**Quantiles(pci\_df\[\'1969\'\])
\#quantiles of the distribution

\_**=** pci\_df**.**plot(column**=**\'1969\', scheme**=**\'Quantiles\',
legend**=True**,

edgecolor**=**\'none\',

legend\_kwds**=**{\'loc\': \'lower right\' \'bbox\_to\_anchor\':(1.5,
0.0)}, figsize**=**(12, 12))

\#This allows us to say something about the clustering and patterns!

20:20 ratio

\#the ratio of the incomes at the 80th percentile over that at the 20th,
in other words it tells how much more income the rich had over the poor.
This model is robust to outliers at the top and bottom of the
distribution

Q5\_1969**.**bins

i\_20\_20 **=** q5\_1969**.**bins\[**-**2\]**/**q5\_1969**.**bins\[0\]

I\_20\_20

Using the function above, we can apply this to all years, using a for
Loop

\#This will tell us the 20:20 ratio across time based on how we found it
for one year.

**def** **ineq\_2020**(values):\#create a function for inequality

q5 **=** mapclassify**.**Quantiles(values)\#define quantile values as q5

**return** q5**.**bins\[**-**2\]**/**q5**.**bins\[0\]\#return the
quantile numbers in the bins at the top 20 percent divided by the bottom
20 percent.

years **=** list(range(1969, 2018))

i\_20\_20\_all **=** numpy**.**array(\[ ineq\_2020(pci\_df\[str(year)\])
**for** year **in** years\])

\#use our function for inequality, take pci for ever year based on the
definition and plot it with x being years and y being our new index,
label

\_ **=** plt**.**plot(years, i\_20\_20\_all)

\_ **=** plt**.**ylabel(\"20:20 ratio\")

\_ **=** plt**.**xlabel(\"Year\")

For other measures of inequality more packages are needed

from pysal.explore import inequality

Next construct the Gini Index, which is a measure of inequality

The Gini coefficient: measures the inequality among values of a
[frequency
distribution](https://en.wikipedia.org/wiki/Frequency_distribution) (for
example, levels of [income](https://en.wikipedia.org/wiki/Income)). A
Gini coefficient of zero expresses perfect equality, where all values
are the same (for example, where everyone has the same income). A Gini
coefficient of one (or 100%) expresses maximal inequality among values
(e.g., for a large number of people, where only one person has all the
income or consumption, and all others have none, the Gini coefficient
will be very nearly one)

Lorenz Curve: a graph on which the cumulative percentage of total
national income (or some other variable) is plotted against the
cumulative percentage of the corresponding population (ranked in
increasing size of share). The extent to which the curve sags below a
straight diagonal line indicates the degree of inequality of
distribution.

Spatially the Gini Index is defined as the ratio of area between the
line of equality and the Lorenze curve.

Constructing the Lorenz as well as Gini Coef.

y **=** pci\_df**.**sort\_values(by**=**\[\'1969\'\])\[\'1969\'\]

Fy **=** (y **/** y**.**sum())**.**cumsum()

import numpy **as** np

**%matplotlib** inline

import matplotlib.pyplot **as** plt

n **=** y**.**shape\[0\]

Fn **=** np**.**arange(1, n**+**1)**/**n

f, ax **=** plt**.**subplots()

ax**.**plot(Fn,Fy)

ax**.**plot(Fn, Fn)

*\#plt.xlim(0, 1.0)*

\#this plots the Lorenz curve and a 45 degree line of equality

\#To examine how this inequality evolves over time we can create a
function for the Lorenze curve

**def** **lorenz**(y):

y **=** np**.**sort(y)

Fy **=** (y **/** y**.**sum())**.**cumsum()

n **=** y**.**shape\[0\]

Fn **=** np**.**arange(1, n**+**1)**/**n

**return** Fy

\#Then we want to use this function to view the curves for each year, so
we need a function that gives us the lorenz by year.

lorenz\_curves **=** np**.**array(\[ lorenz(pci\_df\[str(year)\])
**for** year **in** years\])

lorenz\_curves

Plotting

f, ax **=** plt**.**subplots()

ax**.**plot(Fn,Fn)

**for** c **in** lorenz\_curves:

ax**.**plot(Fn, c)

\#Now let\'s make a code for our Gini Coefficient

g69 **=** inequality**.**gini**.**Gini(pci\_df\[\'1969\'\]**.**values)

G69.g

years **=** \[str(y) **for** y **in** range(1969, 2018)\]

ginis **=**
numpy**.**array(\[inequality**.**gini**.**Gini(pci\_df\[year\]**.**values)**.**g
**for** year **in** years\])

years **=** numpy**.**array(\[int(y) **for** y **in** years\])

\#Now that we have a code to generate ginis, lets make this into a
pandas dataframe and view the dataframe

gini\_df **=** pandas**.**DataFrame(data **=**
numpy**.**hstack(\[\[years, ginis\]\])**.**T, columns**=**\[\'Year\',
\'Gini\'\])

gini\_df\[\'Year\'\] **=** gini\_df\[\'Year\'\]**.**astype(int)

gini\_df**.**head()

\#Now lets plot this inequality

gini\_df**.**index **=** pandas**.**to\_datetime(gini\_df\[\'Year\'\],
format**=**\"%Y\")

gini\_df **=** gini\_df**.**drop(columns**=**\[\"Year\"\])

gini\_df**.**plot(y**=**\[\"Gini\"\])

Spatial Autocorrelation

Calculating Morans I for each year

wq **=**
pysal**.**lib**.**weights**.**Queen**.**from\_dataframe(pci\_df)

wq**.**n

MI **=**
\[pysal**.**explore**.**esda**.**moran**.**Moran(pci\_df\[str(y)\], wq)
**for** y **in** years\]

res **=** np**.**array(\[ (mi**.**I, mi**.**p\_sim) **for** mi **in**
MI\])

res**.**shape

res\_df **=** gini\_df

res\_df\[\'I\'\] **=** res\[:,0\]

res\_df\[\'I pvalue\'\] **=** res\[:,1\]

\_ **=** res\_df\[\[\"Gini\", \"T\", \"I\", \"I
pvalue\"\]\]**.**plot(subplots**=True**, figsize**=**(15,6))

\#this plots our Gini, T, I, and t pvalue

Location Quotient

Location quotient (LQ) is basically a way of quantifying how
concentrated a particular industry, cluster, occupation, or demographic
group is in a region as compared to the nation. It can reveal what makes
a particular region "unique" in comparison to the national average.

In more exact terms, location quotient is a ratio that compares a region
to a larger reference region according to some characteristic or asset.
Suppose X is the amount of some asset in a region (e.g., manufacturing
jobs), and Y is the total amount of assets of comparable types in the
region (e.g., all jobs). X/Y is then the regional "concentration" of
that asset in the region. If X' and Y' are similar data points for some
larger reference region (like a state or nation), then the LQ or
relative concentration of that asset in the region compared to the
nation is (X/Y) / (X'/Y').
[[https://www.economicmodeling.com/wp-content/uploads/2007/10/emsi\_understandinglq.pdf]{.underline}](https://www.economicmodeling.com/wp-content/uploads/2007/10/emsi_understandinglq.pdf)

Regional Diversification Index

HHI= sum(s\^2)

With s= int(100\*e\*l\*sum(e))

HHI is an index of market concentration, In other words, a higher value
of HHI points to more concentration or activity in a specific sector and
lower diversification, while a low value means lower concentration and
more diversification.

\#testing for how to make the index

e = np.array(\[10, 20, 5, 50, 65\])

e.sum()

s = (100 \* e / e.sum())

S

s = np.rint(s).astype(\'i\')

S

s.sum()

hhi\_r = (s\*\*2).sum()

Hhi\_r

\#creating a function for the index

def hhi(e):

s = 100 \* e / e.sum()

s = np.rint(s).astype(\'i\')

return (s\*\*2).sum()

hhivalues = \[\]

for e\_t in e:

print(hhi(e\_t))

hhivalues.append(hhi(e\_t))

hhi\_counties = \[\]

for county in estimated\_dfs.keys():

e = estimated\_dfs\[county\]\[description\].values

hhivalues = \[\]

for e\_t in e:

hhivalues.append(hhi(e\_t))

hhi\_counties.append(hhivalues)

hhi\_counties = np.array(hhi\_counties).T

hh\_df = pandas.DataFrame(data = hhi\_counties,
columns=estimated\_dfs.keys())

hh\_df.columns = \[key.split(\",\")\[0\] for key in
estimated\_dfs.keys()\]

hh\_df.head()

f = plt.figure()

plt.title(\' Herfindahl--Hirschman Index, California Counties\',
color=\'black\')

hh\_df.plot(ax=f.gca())

plt.legend(loc=\'center left\', bbox\_to\_anchor=(1.0, 0.5))

plt.show()

Also have ways for calculating volatility... need to see if rest of
group want that.
