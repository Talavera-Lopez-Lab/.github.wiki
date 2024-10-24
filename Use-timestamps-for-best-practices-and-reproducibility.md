# Best Practices for Timestamping Multiomics Data Objects

- *Created by*: Carlos Talavera-López Ph.D
- *Faculty of Medicine, University of Würzburg*
- *Created on*: 241024
- *Last modified*: 241024

## Why do we need to use timestamps?

- Track different versions of your data
- Identify when analyses were performed
- Maintain reproducibility
- Collaborate effectively with other researchers

## Recommended Format

Use ISO 8601 format: `YYYYMMDD_HHMMSS`  
Example: `20240324_143022` (March 24, 2024, 14:30:22)

## Implementation by Data Type

### AnnData Objects

```python
timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
adata.write(f'processed_data_{timestamp}.h5ad')

adata.uns['processing_history'] = {. # Add the processing history to .uns
    'timestamp': timestamp,
    'preprocessing_step': 'QC_filtering'
}
```

### MuData Objects

```python
timestamp = datetime.now().strftime('%Y%m%d_%H%M%S') # Similar as above, but here we track modalities.
mdata.write(f'multimodal_{timestamp}.h5mu')

for mod in mdata.mod.keys(): 
    mdata.mod[mod].uns['processing_history'] = {
        'timestamp': timestamp,
        'modality': mod
    }
```

### Spatial Data

```python

timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
spatial_data.save(f'spatial_ROI1_{timestamp}.h5ad')

spatial_data.uns['spatial_processing'] = {
    'timestamp': timestamp,
    'ROI': 'ROI1',
    'spatial_method': 'Visium'
}
```

## Directory Structure
When structuring your data for a project, this is the folder structure you need to have. 

```
project/
├── raw_data/
├── processed_data/
│   ├── YYYYMMDD_HHMMSS_preprocessing/
│   ├── YYYYMMDD_HHMMSS_integration/
│   └── YYYYMMDD_HHMMSS_analysis/
└── results/
    └── YYYYMMDD_HHMMSS_figures/
```

### Important!!!

- Never overwrite files - save new versions with timestamps
- Document major processing steps in the README of your repo.
- Use Git for code versioning alongside data timestamps
- Keep raw data unchanged with original timestamps
- Include timestamp in plots filenames in your Notion page to keep track

### Example Workflow

```python
import anndata as ad
import mudata as md
from datetime import datetime

# Load data
adata = ad.read_h5ad('raw_data.h5ad')

# Process
timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
adata.uns['processing_history'] = []
adata.uns['processing_history'].append({
    'timestamp': timestamp,
    'step': 'filtering',
    'parameters': {'min_genes': 200, 'min_cells': 3}
})

# Save
adata.write(f'processed_data/filtered_{timestamp}.h5ad')
```