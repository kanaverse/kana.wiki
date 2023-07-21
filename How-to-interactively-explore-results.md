Kana progressively renders visualizations as each step of the analysis is complete. Explore the wonders of your data in an interactive session within the application. Behold, the screenshot below provides a glimpse of the exploratory environment within Kana.

<img width="1435" alt="image" src="https://github.com/kanaverse/kana/assets/399324/af063574-34ba-485b-a485-3bfe0432226f">


The application comprises three main components:

### Reduced Dimensions Section:
Explore various embeddings computed during the analysis, such as the t-SNE and UMAP. Unravel the mysteries hidden in your data as you journey through these visualizations.

### Marker Section:
- On the right sidebar, delve deeper into the clusters with the **Marker Detection panel**. Here, we identify and show the top markers for each section. You can also filter and rank these markers by various metrics. 
- **The Gene Set Enrichment panel** displays the most overrepresented gene sets among the top markers (default of 100) for any cluster or comparison. And that's not all! 
- **The Cell Type Annotation panel**, powered by the singleR algorithm, labels clusters based on their similarity to reference expression profiles for curated cell types.

### Gallery Section:
Contains diagnostic plots from individual analysis steps.

Kana provides various features to explore the results and perform interactive analysis:

## Automatic Cluster Highlighting:
Hover over dimensionality plots to magically highlight clusters in the annotations.

![image2](https://github.com/kanaverse/kana/assets/399324/4dceee28-3795-42ed-928d-a2b96a622590)


## Explore Cell Annotations:
overlay various cell annotations and select specific groups in the reduced dimensionality plots.

![image8](https://github.com/kanaverse/kana/assets/399324/fb4d8cd5-2579-42d1-a162-2cecf07d60b0)


## Adjustable Color Scale for Contrast:
Use the slider to adjust the color gradient of the plot. Useful when the data is skewed by few lowly or highly expressed cells

![image20](https://github.com/kanaverse/kana/assets/399324/22a56620-4a44-48ba-9ae2-608ae43b3ca2)

## Find Markers for Custom Selections:
Embrace the lasso selection mode to compute markers for custom user-selected cells.

![image6](https://github.com/kanaverse/kana/assets/399324/4275e1c8-72be-4263-80e4-0c0a9ddde2a1)


## Versus Mode for Cluster Comparisons:
Engage the versus mode, where you compare markers between two clusters or two custom selections. Helps identify subtle differences between closely related groups of cells with ease.

![image10](https://github.com/kanaverse/kana/assets/399324/0a4b380e-afd4-43b5-9d0a-9af043961b1e)

You can save results to your browser or download the results as a ZIP to continue your analysis.

<img width="349" alt="image" src="https://github.com/kanaverse/kana/assets/399324/9827e36e-e46f-4f6c-b95a-7f4d367b97ad">

and many more...  Let us know if you have a feature request or notice any insects!