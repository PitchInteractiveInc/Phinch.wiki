###Phinch homepage - [http://phinch.org](http://phinch.org)

Here you can upload your .biom file ([prepared according to these instructions](https://github.com/shujianbu/Phinch/wiki/Quick-Start))


![Homepage](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/homepage.png)

### Parser Window

After clicking "**Load File**" (or importing our test data by clicking "**Load a test file**"), you'll be taken to the parser window. The parser will automatically detect your sample names (including phinchID names for populating graph axes) and all accompanying sample/environmental metadata embedded in the BIOM file. Clicking on the column headers (Phinch Name, BIOM Sample ID, Sample Name, Sequence Reads) will allow you to sort columns in ascending or descending order. The left column can be used to filter out samples according to specific metadata criteria (e.g. selecting a specific numerical range of temperatures, or only including samples collected from "Sediment"). The right-hand list of samples will be updated in real time as you modify the selection of metadata parameters; only those that fit the selected criteria will be displayed.


![Parser](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/parser.png)

### Visualization Gallery

Click "**Proceed to Gallery**" to be taken to the visualization options.

We currently have five visualizations implemented. Each of these can be used to explore and interact with different aspects of your data and metadata. 

* [Taxonomy Bar Chart](#taxbarchart)
* [Bubble Chart](#bubble)
* [Sankey Diagram](#sankey)
* [Donut Partition](#donut)
* [Attributes Column Chart](#attributescc)

Within each visual, users have the option to **download Phinch files** (log files and modified BIOM files), **Export** screenshots of visualizations (as publication-ready vector graphics), and **Share** visuals with collaborators (using a link-sharing function that stores user datasets and visualizations on our servers).

![Export and Share](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/export_share.png)

---

### <a name="taxbarchart"></a>Taxonomy Bar Chart
The Taxonomy Bar Chart is 

![Taxonomy Bar Chart](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/taxbarchart.png)
![Taxonomy Bar Chart 2](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/taxbarchart2.png)
![Taxonomy Bar Chart 3](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/taxbarchart3.png)

### <a name="bubble"></a>Bubble Chart
![Bubble Chart](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/bubble.png)
![Bubble Chart 2](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/bubble_detail.png)

### <a name="sankey"></a>Sankey Diagram
![Sankey](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/sankey.png)
![Sankey Detail](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/sankey_detail.png)

### <a name="donut"></a>Donut Partition
![Donut](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/donutchart.png)

### <a name="attributescc"></a>Attributes Column Chart
![Attributes](https://raw.githubusercontent.com/shujianbu/Phinch/master/wiki/attributes_chart.png)