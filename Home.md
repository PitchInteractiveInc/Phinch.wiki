![Phinch](https://raw.githubusercontent.com/shujianbu/Phinch/master/viz_gallery.png)

Phinch is an open-source framework for visualizing biological data, funded by a grant from the Alfred P. Sloan foundation. This project represents an interdisciplinary collaboration between Pitch Interactive, a data visualization studio in Berkeley, CA, and biological researchers at UC Davis. Whether it's genes, proteins, or microbial species, Phinch provides an interactive visualization tool that allows users to explore and manipulate large biological datasets.

Phinch is optimized for use in the Chrome browser. It currently supports downstream analyses of BIOM files [Biological Observation Matrix](http://biom-format.org), a JSON-formatted file type (.biom) typically used to represent diverse types of genomic data. Any type of tab-delimited file containing biological data can be converted into a BIOM file (see Quick Start Guide below). All sample metadata and taxonomy/ontology information MUST be embedded in the BIOM file before being uploaded.

### Using Phinch

* [[Quick Start Guide|Quick Start]] - how to prepare your data
* [[Visualization Gallery|Visualization Gallery]] - example screenshots
* [[Tutorials|Tutorials]]
* [[Format|Format]] - Guide for formatting your sample metadata before embedding it in the .biom file

### Resources 

* [[Talks|Talks]]
* [[People|People]]
* [Release Notes]()
* [Phinch Google Group](http://groups.google.com/group/phinch) - post here to request software support, ask questions, report bugs and errors, etc.

## Cite Phinch

Our manuscript is currently in preparation. In the meantime, please cite Phinch as follows:

Bik, H.M., Bu, S., Grubbs, W. (manuscript in preparation) Phinch: An interactive, exploratory data visualization framework for environmental sequence data https://github.com/shujianbu/Phinch

## Browser Support

Phinch supports so-called “modern” browsers, which generally means everything _except_ IE8 and below. D3 is tested against Firefox, Chrome (Chromium), Safari (WebKit), and Opera. Parts of Phinch may work in older browsers. You'll need a modern browser to use [SVG](http://www.w3.org/TR/SVG/) and [CSS3 Transitions](http://www.w3.org/TR/css3-transitions/).
