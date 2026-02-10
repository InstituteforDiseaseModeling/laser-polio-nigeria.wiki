## 🦠 Nigeria Polio Data Wheel: Overview

We’ve packaged a curated, versioned dataset of demographic and polio-related inputs for Nigeria as a **Python wheel (`.whl`)** installable via our internal PyPI server. This makes it easy to include structured input data in simulations and calibration workflows without requiring manual file copying or path setup.

---

### ✅ Key Features

#### 1. **Package name**: `nigeria-polio`

* Installable via pip:

  ```bash
  pip install nigeria-polio==2025.4 -i https://packages.idmod.org/api/pypi/idm-pypi-staging/simple
  ```

#### 2. **Includes structured data assets**, such as:

* Age distributions, contact rates, and shapefiles
* Immunity initialization matrices
* Epi timeseries and synthetic datasets
* Regional metadata and scenario files

#### 3. **Installable in headless environments**

* Files are stored *inside* the package and accessed via `importlib.resources`
* Avoids external data mount or hardcoded paths
* Compatible with Docker, cloud agents, and CI workflows

---

## 📦 Bootstrap Extraction Tool

To support local exploration, visualization, or file-based consumption, the wheel includes a **`bootstrap.py`** utility.

### 🛠 How it works

Once the package is installed, run:

```bash
python3 -m nigeria_polio.bootstrap
```

This:

* Extracts all included data files to a local folder (default: `nigeria_polio_data/`)
* Auto-generates a `manifest.py` file that contains pre-resolved `Path` objects to the extracted files, using familiar variable names like:

```python
from pathlib import Path

age_africa = Path("nigeria_polio_data/age_africa.csv")
cbr_nga = Path("nigeria_polio_data/cbr_NGA.json")
...
```

You can also customize the output directory:

```bash
python3 -m nigeria_polio.bootstrap --target my_data_dir/
```

---

## 🔐 Access Control and Authentication

The `nigeria-polio` data wheel is hosted on **our internal, password-protected PyPI staging server**:

```
https://packages.idmod.org/api/pypi/idm-pypi-staging/simple
```

### Access is restricted to authenticated users.

Authentication can be handled in **two ways**:

#### ▶️ Interactive:

You will be prompted for your username and password during pip install:

```bash
pip install nigeria-polio --index-url https://packages.idmod.org/api/pypi/idm-pypi-staging/simple
```

#### 🤖 Non-interactive (e.g. in Docker or CI):

Use a `.netrc` file in your home directory (`~/.netrc`) to store credentials:

```ini
machine packages.idmod.org
login your.email@idmod.org
password your_api_token_or_password
```

Set proper file permissions:

```bash
chmod 600 ~/.netrc
```

Once authenticated, `pip` will automatically use your credentials for package installs from that domain.

---

## 🤝 Benefits for Colleagues

* **Reproducibility**: Data is versioned, wheel-based, and immutable once published
* **Portability**: Works in cloud VMs, Docker, AKS, or local Jupyter sessions
* **Ease of use**: No fragile symlinks, mount points, or environment variables required
* **Optional manual unpacking** for local workflows or debugging
* **Secure access** via private PyPI and credential-controlled installation

---

## Code Proposal

* attaches loading logic to file and presents as an accessible field of the `library`

```python
import importlib.resources as pkg_resources
import json
import zipfile
from pathlib import Path

import geopandas as gpd
import pandas as pd
import yaml

__DATA_PATH__ = Path(pkg_resources.files("nigeria.data")) / "data"

class Loader:
    def __init__(self, data_path: Path = __DATA_PATH__):
        self.data_path = data_path

        return

    data_sets = {
        "age_pyramid": ("Nigeria_age_pyramid_2024.csv", lambda f: pd.read_csv(f)),                   # sample CSV file
        "cbr": ("cbr_NGA.json", lambda f: json.load(f.open("rt"))),                                  # sample JSON file
        "distances": ("distance_matrix_africa_adm2.h5", lambda f: pd.read_hdf(f)),                   # sample HDF5 file
        "regions": ("regions.yaml", lambda f: yaml.safe_load(f.open("rt"))),                         # sample YAML file
        "africa_shapes_adm2": ("shp_africa_low_res.gpkg", lambda f: gpd.read_file(f, layer="adm2")), # sample GeoPackage file
        "sia_historic": ("sia_historic_schedule.csv.zip", lambda f: pd.read_csv(zipfile.ZipFile(f).open(Path(f).stem))), # sample zipped CSV
    }

    # override default __getattr__ to only load requested data into memory
    def __getattr__(self, name):
        if name in self.__dict__:          # if the attribute exists in the source (data is already loaded)
            return getattr(self, name)     # just return the existing attribute (field)
        if name in self.data_sets:         # otherwise, if this is a known dataset
            file_path, loader_func = self.data_sets[name]
            full_path = self.data_path / file_path
            data = loader_func(full_path)  # load the data using the specified loader function
            setattr(self, name, data)      # cache the loaded data (adds to self.__dict__)
            return data
        raise AttributeError(f"'{self.__class__.__name__}' object has no attribute '{name}'")

library = Loader() # We'll export this, e.g. `from nigeria.data import library`
```
