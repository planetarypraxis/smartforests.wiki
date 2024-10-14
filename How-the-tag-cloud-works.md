## What is the tag cloud?

The tag cloud is displayed on the [main page of the website](https://atlas.smartforests.net/en-gb/). It is also displayed on the footer of most other pages, for example on [Logbooks](https://atlas.smartforests.net/en/logbooks/cop26/) and [contributor pages](https://atlas.smartforests.net/en/contributors/danilo-urzedo/).

It is a way in which people navigate the site and is intended to display the inter-relation between topics and the topic of smart forests as a whole.

Authors of the Atlas select tags for content they add to the Atlas based on their understanding of the topic at hand. These tags are then mapped to one another to display this tag cloud.

## Design goals of the tag cloud

The tag cloud is intended to do three things.

1. Work out which topics are more central to the material on the site. This is what drives the main page tag cloud.
2. Work out how topics are related to one another. This is what drives the on page tag cloud.
3. Show this visually.

We want to show the absolute centrality of a topic and the relative centrality of a topic and the set of topics that are related to it. These topics are defined by user selected tags, where a researcher draws on their knowledge of a topic in order to tag it appropriately.

## How does it work?

The tag cloud was initially implemented using an algorithm similar to Google's PageRank algorithm. However, this did not work well for the Atlas, as it is heavily biased towards popular tags, and neglects less frequently used tags.

Now, the tag cloud is implemented using a simpler approach. Each pair of tags are compared to find their relatedness: the frequency they appear together divided by their total frequency. This normalisation means that popular and rare tags are treated as equally important. The cloud is then produced by linking tags together according to their relatedness. Highly related tags will be pulled close together, and less related tags will be allowed to spread out from each other.

## Where can we find the code that relates to the tag cloud?

Describing this is quite complex in words, so it is easier to describe them in code.

- The [TagCloud class](https://github.com/planetarypraxis/smartforests/blob/main/logbooks/models/tag_cloud.py) describes how tag clouds are created. 
- [`tag_cloud.js`](https://github.com/planetarypraxis/smartforests/blob/main/smartforests/static/js/tag_cloud.js) Javascript code handles the display of tag clouds.

The Javascript code depends on [D3.js](https://d3js.org/) and [cola.js](https://ialab.it.monash.edu/webcola/) for displaying the graph. 

In the browser, this uses the [HTML Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) to render the cloud.