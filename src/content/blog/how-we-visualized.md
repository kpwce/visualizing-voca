---
title: 'How We Visualized'
description: 'How and why we created the data visualizations.'
---

A substantial amount of work went into data cleaning, data labeling, and data visualization. Here is how we did it!

## Home

When we were looking at the Voca metadata, we were overwhelmed by its complexity. That was not the experience we wanted to present to our audience on the first page. So, the home page gently introduces the reading and track structure of the archive.

### Scrollytelling

To make the layers of metadata more digestible, we decided to use a scrollytelling narrative to guide the visitor through the various pieces of the the metadata, such as the publication information and tags.

Scrollama.js is used to implement the scrolling. The resizing logic was difficult to get correct. [The Pudding's docs](https://pudding.cool/process/introducing-scrollama/) were very helpful for understanding how the library works.

The color-changing list of tracks was made from scratch with d3.js. It is a list of colored rectangles and text labels.

### Word Cloud

[From "Common mistakes" in From Data to Viz](https://www.data-to-viz.com/graph/wordcloud.html)

> Building a wordcloud is a pitfall on its own, except if it is done for aesthetic reasons.

Aesthetic reasons indeed motivated this word cloud. In Alysa's project development tasks, the visualization is nicknamed "Whimsy Wordcloud," to suggest its playful purpose.

However, the original incentive to get track genres was to be able to analyze uncollected work in Voca (not to build a word cloud!). There was no clear way to identify which tracks corresponded to work, as opposed to an introduction or commentary.

For a first pass, a heuristic was used to classify the tracks. If the track was named `Introduction`, `Welcome`, or `Opening Remarks`, that was a good indicator that it was an introduction. Similar rules were written for conclusions and discussions. If a track was tagged as a `song`, `prose`, `prose poem` or similar, it was likely in that respective category. Some tracks were tagged with multiple genres. If a track was surrounded by double quotes, we defaulted to labeling it as a poem as most poems were not tagged as `poem`. The genre tags were generally better at highlighting things that were not a poem. The heuristic missed a lot of cases and the outcomes required extensive manual review.

Some tracks beginning with `Excerpt ...` might have been from a long poem, short story, or memoir. In that case, research was done on the citation and the exact track needed to be reviewed. Sometimes, a work that may have been classified as one genre by the publisher was interpreted as a different genre when it was read in the reading. Some tracks are difficult to classify, prompting questions about what exactly is a poem?

The metadata was insufficient for determining track genres and we accept that misclassifications still exist among the over 10 thousand tracks classified. The word cloud aims to illustrate that there is so much more than poetry in Voca. The results we got were good enough to identify which tracks had some kind of work that we could analyze for uncollected content.

With around 20 items, we thought the set of tag classes would be fun to explore in a more serendipitous fashion with a word cloud visualization using [d3's wordcloud plugin](https://d3-graph-gallery.com/wordcloud.html). The size of the word is determined by taking the square root of the track category frequency, scaled to be large enough to read while making differences in frequency distinguishable.

## Uncollected Essay

We were really excited about the uncollected poetry in Voca. Uncollected work appears on the track level, but it's often difficult to understand without the surrounding context, i.e., other tracks in the reading.

If one wanted to find uncollected work in Voca's search interface, keywords like "uncollected" could be used, but it wasn't apparent where the results matched the query; it might be in the transcripts, the citation, or the reading description.

We reimagined an interface for discovering uncollected work through an interactive data visualization. This was by far the most interesting visualization for Alysa to make and explore.

Tens of thousands of tracks is difficult to visualize. To decrease the cardinality and preserve the context in which the uncollected work appears, reading tracks are visualized instead.

For labeling uncollected work, we checked if the track had `uncollected` or `unpublished` in its citation and/or description if its classification was some kind of work. For example, it doesn't make as much sense to analyze introductions for instances of uncollected work. Although the Poetry Center suggests a distinction between the two, we found it to be inconsistent and opted to aggregated them into one term, "uncollected". This also had a cleaner visual appearance.

The chart was originally created in Vega-Altair as a part of exploratory data analysis and then expanded in [Observable](https://observablehq.com/following) as a Vega-Lite visual integrated with a modal of tracks. After a lot of debugging with Google Gemini and the help of Devin Bayley at the Data Cooperative, the chart and scrollable table made it into our website.

The visualization enables a summary of all uncollected and unpublished work in readings. It surprised us that around a tenth of the tracks had uncollected work, spanning around a quarter of the readings. The chart also allows us to understand temporal patterns and potential interactions between readings. A lot of reading events are collaborative but often get split into multiple Voca readings by reader so the y-axis on the chart made interactions between readers, possibly influencing which poems they read, easier to explore. Clicking on a colored point brings up the track-level breakdown with citation information, track classification, and track name. It situates the uncollected work in the broader context of the reading.

That all said, the chart is not the most intuitive and usable interface, so a table representation is provided, too.

## Tags Essay

The tags essay aimed to dig into the complexity and scale of the topic tags on readings and track.

### Cloud of words

Interestingly enough, the topic tags began as a word cloud. However, there are way too many tags at the moment for a word cloud visualization to be feasible. To illustrate this point, we made our own cloud of the ~3000 reading tags with HTML5 Canvas.

### Missing Tags over Years

For readings and tracks separately, we created a nested map from year → (number of tags → count/frequency).

Then we created an interactive visualization with filtering in Vega-Altair, that was exported to Vega-Lite to be integrated with our HTML site.

### Most Frequent Tags

We were also curious about what tags appeared most often in readings and tracks, as well as whether there was any correlation between them. Getting reading and track tags is a straightforward aggregation of tags in the respective fields.

Getting co-occuring tags is a little bit more involved. We wrote an algorithm in Python for producing this, and the logic follows:

1. The reading URL is a key to identify a reading uniquely, as well as the reading a track pertains to. Create a map from reading URL → reading tags.
2. Create a map from reading URL → track tags. Track tags is a bag (including duplicates) of all tags from the tracks under the same reading.
3. Create a frequency map of reading-track tag pairs. To do so, take the Cartesian product between the set of reading tags and the set of track tags, for every reading.
4. Inspect the frequency map, which shows the co-occuring tags.


### Zoomable Circle Typology

To try to grasp the semantic field of the tags, we decided to try to develop a typology for the reading tags. This is how we did it:

1. In Python, we used small language model (`all-MiniLM-L6-v2`) to get sentence embeddings for the tags that captured semantics.

2. We clustered the tags, using the embeddings, with a k-means algorithm. We ended up with 49 clusters, based on the silhouette score (though scores were unsurprisingly low, demonstrating poorly defined clusters) and qualitative evaluation. This amount was a sweet spot between having to make the clusters finer in our typology and having way too many clusters to understand a bigger picture.

3. We labeled the overarching meaning relating the tags within a cluster. This was imperfect but allowed us to generate first-level categories for the tags.

4. We manually moved each cluster into the different first-level categories, refining and defining subcategories. Sometimes this meant breaking clusters apart.

4. We also cleaned up the typos and clearly duplicated tags with OpenRefine.

This process sent us into many internal dilemmas on how to classify things, if we should classify things, and why things existed in the first place. We attempted to express this in the rest of the essay. There are many layers of interpretation at play in the tags and in our visualizations. Alysa originally attempted to put this in a treemap using [Mike Bostock's zoomable treemap example](https://observablehq.com/@d3/zoomable-treemap), but the rigid tiling made the chart unusable. Thus, [Mike Bostock's zoomable circle packing example](https://observablehq.com/@d3/zoomable-circle-packing) provided an underlying structure to our own visualization in zoomable circles.

## Metapoetry Essay

One of our questions in this project was exploring ways the audience can interact with the metadata.

Across the two of us, at least 50 hours of work during the semester was put into engaging with the tags, whether that was creating typology, finagling with the D3 visualizations, or discussing yet another classification crisis. We reflected on these engagements through visual and written artwork, in addition to the Tumultuous Tags essay. We also wanted to share this experience with others with more interactivity.

Using spaCy, a natural language processing library in Python, we tagged the tags by parts of speech.

Then, we used this to write a metapoem with the tags and created a magnet poetry set at Catalyst Studios, where we learned to vinyl print.

![Vinyl printing at Catalyst Studios](../../assets/how-we-visualized/vinyl_printing.jpg)

## Visuals

The photos were taken by Alysa.

The map on the metapoetry section was created using the U.S. locations category in our tag typology in Adobe Illustrator by Maryelizabeth.

Our project is text-heavy so we wanted to focus on more visuals. We drew creatures from a 2012 reading that did a poetic inventory of Saguaro National Park (see an elf owl in the uncollected essay), as well as a coyote for our tags section and a fig tree for the uncollected section. Photoshop and Illustrator were used for the artwork.

| Saguaro | Arizona Blonde |
| :---: | :---: |
| ![Drawing of saguaro cactus](../../assets/how-we-visualized/Saguaro.png) | ![Drawing of Arizona blonde tarantula](../../assets/how-we-visualized/Tarantula.png) |