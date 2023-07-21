Kana supports single-cell datasets stored in various formats for your conveience 

- **ExperimentHub**: Import a dataset from Bioconductor’s ExperimentHub.
- **Matrix Market (MTX)**: If you have a 10x dataset stored in mtx format, choose this option. Import a mtx file, barcode, and a feature gene file.
- **10X HDF5 Matrix**:  For those with 10x datasets stored as H5 in version V3. 
- **ZIP File**: Have a dataset stored ArtifactDB formatted zip file? No problem!
- **ZIP File**: And yes, if you have an RDS file from R, we'll work our magic on that too!

Kana supports multi-modal analysis of single-cell datasets. Kana currently supports RNA-seq, CITE-seq, Perturb-seq, and similar CRISPR-based modalities.

## Load single dataset:
when you load a single dataset, Kana automatically identifies default dataset parameters, determining the analysis type (single-modal vs. multi-modal).

<img width="580" alt="image" src="https://github.com/kanaverse/kana/assets/399324/283882d3-4252-4c11-9876-5319825b34d2">

Additionally, you have the power to:

#### Perform batch correction

If batch information is present, you can specify the annotation column containing it. We offer various batch correction methods, including no correction, linear regression, or mutual nearest neighbor (MNN) correction. 
- The default MNN correction is perfect for situations with different cell type compositions across samples. 
- If you prefer a simpler approach with consistent batch effects, go for linear regression. 
- You can also choose not to correct if you find sample-sample differences intriguing.

<img width="568" alt="image" src="https://github.com/kanaverse/kana/assets/399324/2fd5dffa-ec00-43e6-bd94-cbaa0600da45">
 
or 

#### Perform analysis on a subset of cells

To focus on specific cells, use this option to perform analysis only on a subset. Filter cells based on desired annotations before running any analysis steps. For example, you can keep cells whose annotation for “level1class” is “astrocytes” or “microglia” using the interface.

<img width="544" alt="image" src="https://github.com/kanaverse/kana/assets/399324/de06e789-8d47-4e0a-87a5-b0bd52d6ccc7">


## Load multiple datasets

You can import more than one dataset into Kana. In this scenario, each dataset is considered as a batch and performs data integration for each modality. 

You are free to mix and match input data formats, in the screenshot below, I’ve added multiple datasets, one from ExperimentHub  and another from a local H5AD.

<img width="1156" alt="image" src="https://github.com/kanaverse/kana/assets/399324/8c906ed9-f50d-4cc7-a784-d6ee98f10e71">
