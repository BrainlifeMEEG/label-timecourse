<h1 align="center">Extract Source Time Series</h1>

<p align="center">
  Extracts mean source time courses for selected labels of a FreeSurfer atlas from an MEG/EEG source estimate with MNE-Python, and outputs a timeseries table, surface GIfTI time courses and a report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.932"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.932-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Extracts mean source time courses for selected labels of a FreeSurfer atlas from an MEG/EEG source estimate with MNE-Python, and outputs a timeseries table, surface GIfTI time courses and a report.**

Reads the source estimate with `mne.read_source_estimate` (left and right hemisphere `.stc` files), loads the atlas labels with `mne.read_labels_from_annot` (all of them, or only the requested `labels`), averages the source amplitude within each label at every time point with `SourceEstimate.in_label`, paints each label's time course back onto the vertices of that label in one GIfTI file per hemisphere, and plots the time courses and the label locations (offscreen `mne.viz.get_brain_class()` renders) into figures and an `mne.Report`. A `product.json` with the processing messages and the main figures is also written. Use it to get ROI time series from source-localised MEG/EEG. It needs a source estimate and, optionally, the subject's FreeSurfer directory with the atlas annotation (without it, the `fsaverage` template is used), and a FreeSurfer license must be available to `main`.

| | |
|---|---|
| **Inputs** | `neuro/meeg/stc` · `neuro/freesurfer` (optional) |
| **Outputs** | `generic/timeseries` · `neuro/surface/data` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne-freesurfer:1.12.1-7.4.1` |
| **Resources** | 1 CPU · 8 GB memory · 0.5 h walltime |
| **Requires** | `FS_LICENSE` (or `FREESURFER_LICENSE`) |
| **Run it** | [doi.org/10.25663/brainlife.app.932](https://doi.org/10.25663/brainlife.app.932) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `stc-lh` | `neuro/meeg/stc` | yes, unless `stc` is set | Path to the left-hemisphere `*-lh.stc` file of the source estimate; the right-hemisphere file is read from the same location. This is the key brainlife.io fills in (the registration also passes `stc-rh`, which the code does not read). Takes precedence over `stc`. If the file does not exist, the first `*-lh.stc` found in the same directory is used. |
| `stc` | `neuro/meeg/stc` | yes, unless `stc-lh` is set | Directory containing `*-lh.stc` and `*-rh.stc` (the first `*-lh.stc` found is used), or the base path of the pair (without the `-lh.stc` suffix). Used for local runs. |
| `output` | `neuro/freesurfer` | no | FreeSurfer subject directory (output of `recon-all`) providing the atlas annotation and the inflated surfaces. This is the key brainlife.io fills in. |
| `freesurfer` | `neuro/freesurfer` | no | Same as `output`, for local runs; takes precedence over `output`. If neither is given, or no FreeSurfer subject is found in the directory, the App falls back to the `fsaverage` template. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `generic/timeseries` | Label time courses (`timeseries.tsv.gz`, one row per time point and one column per label) and their metadata (`timeseries.json`: sampling frequency, start time, label names, atlas). |
| `out_surface` | `neuro/surface/data` | Vertex-wise label time courses on the inflated surface (`left.gii`, `right.gii`), one hemisphere per file. |
| `out_figs` | `generic/image/png` | Time course plots per processed hemisphere (`label_tc_lh.png`, `label_tc_rh.png`) and, when the offscreen 3D rendering works, brain renders of the extracted labels (`brain_labels_lh.png`, `brain_labels_rh.png`) and of the full atlas annotation (`brain_annotation_lh.png`, `brain_annotation_rh.png`). |
| `out_report` | `report/html` | HTML report with the time course plots and brain renders (`report.html`). |

<details>
<summary><b>Parameters</b> (4)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `atlas` | string | `aparc` | FreeSurfer parcellation (annotation) to read the labels from, e.g. `aparc` or `aparc.a2009s`. |
| `labels` | string | `""` (all labels) | Comma-separated label names to extract. Names may be given with or without the `-lh`/`-rh` suffix. Blank extracts every label of the atlas. |
| `hemi` | enum | `both` | Hemisphere to process: `lh`, `rh` or `both`. |
| `subject` | string | `None` (auto-detected) | FreeSurfer subject name. When omitted or blank it is taken from the FreeSurfer input directory, or set to `fsaverage` when no FreeSurfer input is given. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.932](https://doi.org/10.25663/brainlife.app.932), choose the `neuro/meeg/stc` dataset (`stc-lh`) and, optionally, the `neuro/freesurfer` dataset (`output`) from your project, set the parameters and press **Execute**. The results are saved to your project as `generic/timeseries`, `neuro/surface/data` and `report/html`.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne-freesurfer:1.12.1-7.4.1`) and a FreeSurfer license: `main` stops unless `FS_LICENSE` (path to the license file) or `FREESURFER_LICENSE` (the license text) is set in your environment.

1. Clone this repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/label-timecourse.git
   cd label-timecourse
   ```

2. Create `config.json` with the paths to your inputs and the parameters:

   ```json
   {
       "stc-lh": "/path/to/stc/example-lh.stc",
       "freesurfer": "/path/to/freesurfer/subject",
       "subject": "",
       "atlas": "aparc",
       "labels": "",
       "hemi": "both"
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

   `main` copies the FreeSurfer license to `license.txt` in the working directory, replacing the repository's own `license.txt`. Restore it afterwards with `git checkout license.txt` and do not commit the replaced file.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `atlas` | string | `aparc` | FreeSurfer parcellation (annotation) to read the labels from via `mne.read_labels_from_annot`, e.g. `aparc` or `aparc.a2009s`. |
| `labels` | string | `""` (all labels) | Comma-separated label names to extract (e.g. `precuneus` for `aparc`). Names may be given with or without the `-lh`/`-rh` suffix. Blank extracts every label of the atlas; if none of the requested names is found the App stops with an error. |
| `hemi` | enum | `both` | Hemisphere to process: `lh`, `rh` or `both`. |
| `subject` | string | `None` (auto-detected) | FreeSurfer subject name. When omitted or blank it is taken from the FreeSurfer input directory (its own name when it contains an `mri` folder, otherwise the first sub-directory that does), or set to `fsaverage` when no FreeSurfer input is given. |

A blank value (`""`) is read as `None`. For `atlas` and `hemi` this means the default applies; for `labels` it means all labels are extracted; for `subject` it means the name is auto-detected. The input path keys `stc-lh`, `stc`, `output` and `freesurfer` are described under Inputs above.

## Local Testing

With MNE-Python, nibabel and matplotlib (and PyVista for the brain renders) available in your Python environment, edit `config.json` to point `stc` (or `stc-lh`) and `freesurfer` at your files and directories, then run from the app directory:

```bash
python3 main.py
```

## Technical Details

The label time course is the mean of the source amplitudes over the label's vertices that are present in the source estimate (`stc.in_label(label).data.mean(axis=0)`). The GIfTI files have one data array per time point and one value per vertex of the subject's inflated surface (`surf/<hemi>.inflated`): the vertices of each extracted label that are in the source estimate carry that label's time course and all other vertices are 0. A hemisphere whose surface file is missing is skipped with a warning.

The brain renders use an offscreen 3D backend; if they cannot be produced, a warning is added to `product.json` and the App still saves the time courses, the surface files and the report. Fatal problems (no `*-lh.stc` found, unreadable source estimate or atlas, no matching label) are written to `product.json` and stop the App with a non-zero exit code.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Extract Source Time Series. brainlife.io App. [doi:10.25663/brainlife.app.932](https://doi.org/10.25663/brainlife.app.932)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Fischl. FreeSurfer. *NeuroImage* 62:774-781 (2012). [doi:10.1016/j.neuroimage.2012.01.021](https://doi.org/10.1016/j.neuroimage.2012.01.021)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- obVdo (https://github.com/obVdo)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
