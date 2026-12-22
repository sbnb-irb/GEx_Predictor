# Processing

Notebooks documenting how the LINCS gene-expression data was processed into the
Chemical Checker bioactivity space and the nearest-neighbour tables that the kNN
imputation uses.

They record the steps and parameters that were run. Reproducing them end to end needs a
local [Chemical Checker](https://gitlabsbnb.irbbarcelona.org/packages/chemical_checker)
(CC) instance; the large intermediates (GLOBAL signatures, neighbour tables) are
available on request.

| Step | Notebook | Produces |
|---|---|---|
| 1 | [`01_cc_space_D1.003.ipynb`](01_cc_space_D1.003.ipynb) | The **D1.003** CC space, `sign0` to `sign4`, from the LINCS matrix (20,131 x 1,035) |
| 2 | [`02_signaturizer_global.ipynb`](02_signaturizer_global.ipynb) | The exported signaturizer, and the **GLOBAL signature** (3,200-d) of every compound |
| 3 | [`03_faiss_neighbors.ipynb`](03_faiss_neighbors.ipynb) | Nearest LINCS neighbours in GLOBAL space (FAISS), and the p-value distance thresholds |

These outputs are the inputs to the kNN imputation in
[`../notebook/knn_imputation.ipynb`](../notebook/knn_imputation.ipynb).

Step 1 follows the standard CC data-curation protocol; see the CC repository above and
the CC Protocols publication (Comajuncosa-Creus et al.) for the method itself.

Steps 1-3 read a CC configuration file via `CC_CONFIG`;
[`cc_config.template.json`](cc_config.template.json) shows its structure. 

Beyond the package requirements, these notebooks need `chemicalchecker`, `signaturizer`,
`faiss`, `rdkit` and `h5py`.
