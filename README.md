# DatasetWiz - Minimal Code Version

This is a minimal version of the DatasetWiz codebase containing only the essential functional code for:
- **DatasetWiz**: Main Django web application
- **DimCompare**: Dimensionality reduction comparison visualization
- **BarDar**: Bar and radar chart for clustering quality metrics

## Project Structure

```
DatasetWizFinal_Minimal/
├── manage.py                    # Django management script
├── requirements.txt             # Python dependencies (minimal)
├── README.md                    # This file
├── datasetwiz/                  # Django project settings
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
└── dashboard/                   # Main Django app
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py               # Dataset model
    ├── views.py                # API views for DimCompare & BarDar
    ├── utils.py                # Utility functions (optimal clusters)
    ├── sdbw.py                 # S_Dbw clustering metric
    ├── urls.py
    ├── tests.py
    ├── static/
    │   └── dashboard/
    │       └── js/
    │           ├── dimcompare.js      # DimCompare D3.js visualization
    │           ├── bardar.js          # BarDar standard view
    │           └── bardar-stacked.js  # BarDar stacked view
    └── templates/
        └── dashboard/
            ├── base.html       # Base template
            ├── upload.html     # Dataset upload page
            └── visualize.html  # Main visualization page
```

## Key Components

### Backend (Python/Django)
- **views.py**: Contains `compute_dimcompare()` and `compute_bardar()` API endpoints
- **models.py**: Dataset model with CSV file handling
- **sdbw.py**: S_Dbw clustering quality metric implementation
- **utils.py**: Utility for finding optimal cluster count

### Frontend (JavaScript/D3.js)
- **dimcompare.js**: DimCompare class for dual-view dimensionality reduction visualization
- **bardar.js**: BarDar class for radar + bar chart metric comparison
- **bardar-stacked.js**: BarDarStacked class for stacked bar variant

## Algorithms Implemented

### Dimensionality Reduction
- PCA (Principal Component Analysis)
- t-SNE (t-Distributed Stochastic Neighbor Embedding)
- UMAP (Uniform Manifold Approximation and Projection)
- MDS (Multidimensional Scaling)

### Clustering Metrics
- Silhouette Score
- Calinski-Harabasz Index
- Davies-Bouldin Index
- S_Dbw Index (custom implementation)

## Notes

This is a code-only version without:
- Virtual environment (venv/)
- Database (db.sqlite3)
- Media/uploaded files (media/)
- Static files collection (staticfiles/)
- Test datasets
- Documentation/thesis files

To run the full application, you would need to:
1. Create a virtual environment
2. Install dependencies: `pip install -r requirements.txt`
3. Run migrations: `python manage.py migrate`
4. Run the server: `python manage.py runserver`

