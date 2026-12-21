# Protein Studio v0.2.12 | Windows user guide

[日本語](USER_GUIDE_JA.md) · [Windows download](https://github.com/Sinoa0702/protein-studio/releases/tag/v0.2.12) · [Project README](https://github.com/Sinoa0702/protein-studio)

Open one reference complex, inspect several candidates in 3D, then compare their interfaces in V4 BinderBench and save the results as a CSV. The walkthrough uses the three synthetic candidates D1–D3 included in the release.

**For contact counts and buried surface areas, you can start with the complex PDB files alone.** A total with the default weights also requires confidence data and ProteinMPNN scores for the candidates. Analysis runs locally. The viewer and V4 work without SoluProt, WSL or additional prediction models.

[Set up](#setup) · [Run D1–D3](#demo) · [Check the CSV](#csv) · [Read the scores](#scores) · [Use your PDBs](#inputs) · [Troubleshoot](#help) · [Verification](#checks)

<a name="setup"></a>

## 1. Set up on Windows

### In File Explorer and the installer

1. Open the [v0.2.12 release](https://github.com/Sinoa0702/protein-studio/releases/tag/v0.2.12). Under **Assets**, download [Protein_Studio_v0.2.12_Windows.1.zip](https://github.com/Sinoa0702/protein-studio/releases/download/v0.2.12/Protein_Studio_v0.2.12_Windows.1.zip). Skip GitHub’s automatically generated **Source code (zip)**.
2. Right-click the ZIP, choose **Extract All**, and extract the entire archive into a new folder. Find the folder containing `Launch_Protein_Studio.cmd`, `app.py`, `requirements-v4.txt`, `examples` and `vendor`. All paths below start there.
3. This package needs [Python for Windows](https://www.python.org/downloads/windows/) **3.12** with Tcl/Tk. It does not include a standalone EXE. If Python 3.12 is already installed, check it below. The `py` launcher is optional.

### First-time setup in PowerShell

Open the extracted folder containing `requirements-v4.txt` in File Explorer. Type `powershell` in the address bar and press Enter. Choose **A or B** and run one line at a time in the same window. If `py` is missing, switch to B. For other errors, see [Troubleshooting](#help) before continuing.

<a name="setup-py"></a>

#### A. If `py -3.12` works

```powershell
py -3.12 --version
py -3.12 -m tkinter
```

Check that the version is `Python 3.12.x`. When the Tk test window opens, close it. Run the next command to create the virtual environment. Then skip to [Install packages](#setup-install).

```powershell
py -3.12 -m venv .venv
```

<a name="setup-path"></a>

#### B. If PowerShell cannot find `py` but you have Python 3.12

PowerShell may be unable to find `py` even when Python and Tk are installed. Replace `C:\path\to\python.exe` inside the quotes with the full path to **your Python 3.12 executable**. Keep the quotes around the path. If you do not have a Python 3.12 executable, you cannot use this method. Install Python 3.12 with Tcl/Tk first.

```powershell
$python312 = 'C:\path\to\python.exe'
& $python312 --version
& $python312 -m tkinter
```

Check that the version is `Python 3.12.x`. Close the Tk test window before creating the virtual environment.

```powershell
& $python312 -m venv .venv
```

<a name="setup-install"></a>

#### Install packages and start the app (both methods)

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-v4.txt
```

This installs NumPy, pandas, openpyxl and Pillow in the app’s `.venv`. The first download usually needs an internet connection. Wait for the prompt to return without errors, then run the launcher.

```powershell
.\Launch_Protein_Studio.cmd
```

**Check** for the viewer on the left and the candidate list on the right. The **V4 BinderBench** chain selectors should be visible. **No reference** is expected at startup.

### Subsequent launches

In the same extracted folder, run `.\Launch_Protein_Studio.cmd` in PowerShell. The launcher looks for the local `.venv` first. You can skip environment creation, activation and package installation. File Explorer may show **Launch_Protein_Studio.cmd** as **Launch_Protein_Studio** if extensions are hidden. [Double-click launch has not been verified](#checks).

<a name="demo"></a>

## 2. Compare the three synthetic candidates

The screenshots below show the released application running under Tk on Linux. Windows controls and path separators may look different. All demo coordinates, sequences and auxiliary inputs are synthetic test data.

### Step 1. Open one reference complex

Click **Open Reference…** and open `examples/synthetic_demo/reference/reference.pdb`. The top bar should now read **Reference · reference.pdb**.

![The reference filename and the buttons for adding, importing and clearing structures](docs/assets/guide-01-reference.png)

### Step 2. Import all three candidates with their inputs

Click **Import Candidate Folder…** and select **`examples/synthetic_demo/candidates`**. This folder contains both the PDBs under `00_PDB` and the supporting files under `inputs`. Selecting only `00_PDB` leaves the sibling folder `inputs` outside the search.

| ID | PDB | Confidence JSON | MPNN | MPNN source |
| --- | --- | --- | ---: | --- |
| D1 | `00_PDB/D1 sample.pdb` | `inputs/D1/complex_scores.json` | 0.83 | `inputs/D1/mpnn.json` |
| D2 | `00_PDB/D2 sample.pdb` | `inputs/D2/complex_scores.json` | 1.17 | `inputs/D2/mpnn.json` |
| D3 | `00_PDB/D3 sample.pdb` | `inputs/D3/complex_scores.json` | 0.92 | `inputs/D3/mpnn.json` |

![Import preview with all three rows ready. The detail pane shows the JSON and MPNN source for D2](docs/assets/guide-02-matches.png)

**Check** each row against the table. Click a row to read its paths below the list. IDs appear in lowercase, such as `d1`. Look for `[designed_positions_NLL]` in the source, **Ready** under **Link status**, and a checkmark in the **Apply** column for all three candidates. The blue highlight identifies the row you are inspecting. The checkmarks determine which rows **Apply selected** imports. Click it now. Comparison starts only when you request it.

### Step 3. Inspect the structures and check the chain roles

Click D1, D2 and D3 in turn in the **Candidate** list. In **Candidate** view, the structure and filename on the left follow the selected row. Choose **Reference** to see the reference or **Overlay** to superimpose the structures when the target correspondence can be verified.

![D2 selected before comparison. The structure is on the left, with three candidate rows and the chain selectors on the right](docs/assets/guide-03-viewer.png)

| Action | Result |
| --- | --- |
| Drag near the center or along the rim | Rotate the structure or roll it in the plane of the screen |
| Scroll the wheel or hold Shift and drag | Zoom or pan |
| Click **Reset view** | Restore the initial view |
| Click a residue in the sequence bar or in 3D | Highlight it in both places. Click the selection again to clear it. |
| Drag along the sequence bar | Select a range within a chain |

In **V4 BinderBench**, choose the chain being compared as **binder** and the common target as **target**. Check the candidate settings on each row.

| Structure | binder | target |
| --- | :---: | :---: |
| Reference | A | C |
| Candidate (each of D1, D2 and D3) | A | B |

**Check** that selecting D2 shows `D2 sample.pdb` below the viewer and the chain assignments above on the right. These letters apply to this example. Your own complexes may use different chains.

### Step 4. Apply the demo settings and run the comparison

1. Open **Batch settings…** and click **No fixed positions** to clear the fixed-residue field.
2. For this demo, turn on **All candidate PDB B-factors represent predicted pLDDT**. The synthetic PDBs use this field to test the pLDDT input.
3. Click **Restore default weights**. The entries should read 40, 25, 20, 10 and 5 from top to bottom. Confirm **Total: 100%** and click **Apply**.

![Batch settings with no fixed residues, the pLDDT option selected and default weights totaling 100 percent](docs/assets/guide-04-settings.png)

> **Recheck this option before loading experimental structures.** In an X-ray structure, the B-factor is a temperature factor that reflects atomic displacement and other effects. Interpreting it as a prediction confidence would give the score a false meaning. This option applies to every candidate. Enable it only when you know that every candidate stores predicted pLDDT (0–100) in this field. The numeric range alone cannot establish that.

Click **Compare batch** and wait. Check for **3 complete · 0 error(s)** and separately confirm that all three rows show numbers in **Total (PS)**. Select D2 to see its five components below the controls.

![Results for D1–D3 with the D2 breakdown. D2 has 87.72 points, 167 contacting residue pairs and 968.05 square angstroms of buried target surface](docs/assets/guide-05-results.png)

**If you only need interface contacts**, read `5 Å pairs · Target Å²`. The first number counts contacting residue pairs. The second gives the buried area on the target. In **Interface contacts**, choose **Residue pairs ≤5 Å** or **Salt bridges ≤4 Å** to inspect individual atoms and distances. You can use the available structural measurements even if the total is incomplete.

### Step 5. Save the comparison as a CSV

Return to **V4 BinderBench** and click **Export CSV…**. Choose a destination, give the file a name such as `D1-D3.csv`, then open the saved file. The **SoluProt** tab switches export to a single-chain prediction, so check the active tab before saving.

**Check** for three candidate rows below the header. **All columns** controls which columns appear on screen. The CSV includes component values, weights, contributions and missing inputs even when the box is clear. Review the full export for local file paths before sharing it.

<a name="csv"></a>

## 3. Check five columns in the CSV

[Download the five-column extract from the actual demo export](docs/assets/D1-D3_selected_columns.csv). The table below rounds areas to two decimal places and totals to three.

| Candidate | Scored pairs ≤5 Å | Target buried (Å²) | Weighted total (uncapped) | Legacy Full V4 |
| --- | ---: | ---: | ---: | ---: |
| D1 sample.pdb | 216 | 1105.41 | 101.888 | 93.689 |
| D2 sample.pdb | 167 | 968.05 | 87.720 | 75.844 |
| D3 sample.pdb | 126 | 861.19 | 81.613 | 53.691 |

Find the file in `Candidate`, then compare the next two columns with `5 Å pairs · Target Å²` on screen. `Weighted total (uncapped)` corresponds to **Total (PS)**. The final column, **Legacy Full V4**, uses a different scoring method. D2’s `87.72` and `87.720` differ only in display precision.

<a name="scores"></a>

## 4. Read the V4 results

### Five components of Total (PS)

The application version is **v0.2.12**. The scoring method is labeled **PS 0.2.5**. The detail pane shows **Raw** (the measured or supplied value), **Score** (the converted value), **Weight** and **Points** (the contribution to the total).

| Component | Default | Source and interpretation |
| --- | ---: | --- |
| Contacts + salt bonus | 40% | The candidate’s contact score relative to the reference, calculated from their PDBs. The reference sets the baseline at 100. |
| Contact PAE | 25% | The candidate JSON supplies predicted aligned error (PAE, Å). V4 averages both directions for contacting residue pairs. Lower error ranges earn higher scores. |
| ipTM | 20% | Confidence in the relative placement of chains, from the candidate JSON. The 0–1 value is multiplied by 100. |
| Interface pLDDT | 10% | With the pLDDT option enabled, V4 averages the interface B-factor values separately for each candidate chain, then averages those two means. |
| ProteinMPNN | 5% | Negative log-likelihood (NLL) for the designed positions of this candidate. Lower NLL ranges earn higher scores in V4. |

**Points = Score × Weight (%) ÷ 100**. Add the five contributions to get **Total (PS)**. Summing rounded values on screen may give a slightly different last digit.

### Why the contact ratio can exceed 100%

- For each complex, count a binder–target residue pair once if any atom pair accepted by the V4 reader is within 5 Å. This includes recorded hydrogens and alternate locations when present.
- Add **0.5** once per qualifying inter-chain salt-bridge candidate. The selected side-chain atoms must place Lys NZ or Arg NE/NH1/NH2 within 4 Å of Asp OD1/OD2 or Glu OE1/OE2 on the other chain.
- The raw contact value is `residue pairs within 5 Å + 0.5 × salt-bridge candidate pairs`. The converted score is `100 × candidate raw value ÷ reference raw value`. The ratio is unavailable if the reference has no contacts or if any contacting reference target position cannot be mapped.

For example, a **120%** contact ratio at a **40%** weight contributes **120 × 0.40 = 48 points**. The ratio is uncapped, so the total can also exceed 100.

### Three different percentages for D2

Open **Interface contacts → Target interface changes**. D2 keeps every contacting target residue from the reference while making fewer residue-pair contacts and burying less surface area.

![The D2 target interface panel reports 100% retention of 49 target residues and a 95.58% buried area ratio](docs/assets/guide-06-interface.png)

| Question | D2 result | Effect on Total (PS) |
| --- | --- | --- |
| How does the contact score, including the salt bonus, compare with the reference? | Candidate 167 + 0.5 × 2 = 168. Reference 179 + 0.5 × 3 = 180.5. The ratio is 93.07%. | **37.23 points** at 40% |
| How many original target residues still contact the binder? | **Reference interface retention** is 49/49 = 100%, shown as `Reference contact residues retained (5 Å)`. Each target residue counts once. The percentage is withheld if the mapping is incomplete. | Display only |
| How much target surface does the binder cover? | **Target buried SASA** is 968.05 Å², or 95.58% of the reference’s 1012.78 Å². | Area and ratio are display only |

Buried area is the target’s solvent-accessible surface area (SASA) alone minus its SASA with the binder present, using the same coordinates. It is an area in Å². Newly contacting target residues receive no separate bonus.

### Weights, missing values and Legacy Full V4

Use **Batch settings…** or **Score weights (%)…** to set each weight between 0% and 100%. **Apply** becomes available when the sum is exactly 100%. A component at 0% may be omitted. A missing component with a positive weight makes the total **Incomplete**. The other components keep their weights.

![D2 after running with the pLDDT option off. The total is incomplete and the Missing line identifies Interface pLDDT](docs/assets/guide-07-missing.png)

**A completed run can still have an incomplete score.** With the pLDDT option off in this example, all three candidates finish processing, but the details show `Missing: Interface pLDDT` and the CSV total is blank. Select each row to check for missing components.

Find **Legacy Full V4** by enabling **All columns** and scrolling right, or by opening the CSV. The original engine requires all five components, the pLDDT declaration, multiple successfully processed candidates and a valid, nonzero range for contact normalization. Adding or removing candidates can change this normalization. Compare Legacy scores **within the same batch**. Setting a PS weight to zero does not relax these requirements.

The **Analysis** column describes the legacy evaluation. **Structure-only** indicates no linked JSON or MPNN value. **Partial inputs** indicates that some auxiliary input is present but the full legacy requirements are unmet. A PS total can still be available in this case. If the legacy engine rejects an input, the row can show **Legacy input error** even when processing is complete.

> These calculations compare structural models. They cannot establish experimental binding or affinity. To assess an affinity difference, compare measurements such as dissociation constants (K_D) obtained under the same conditions.

<a name="inputs"></a>

## 5. Switch to your own PDB files

**Clear Candidates** removes the candidates, selection, linked inputs and candidate results while keeping the reference. **Clear Reference** keeps candidates and invalidates results calculated with the previous reference. To replace both, click both buttons and review **Batch settings…** again. Original files and exported CSVs remain on disk.

### What to supply

| Goal | Input |
| --- | --- |
| Compare structures | One reference and at least one candidate. Each `.pdb` must contain a single complex model with two distinct, named binder and target chains represented by `ATOM` coordinates. |
| Read Contact PAE and ipTM | One confidence JSON from the same prediction as each candidate. |
| Use Interface pLDDT | Confirmation that every candidate PDB stores predicted pLDDT in the B-factor field. |
| Use ProteinMPNN | The NLL calculated for the designed positions of each candidate. |

Use **Add Candidates…** to select one or more individual PDBs, or **Import Candidate Folder…** for a folder and its subfolders. Protein Studio reads existing predictions. It cannot generate confidence data or ProteinMPNN scores from a PDB alone.

### JSON and PAE order

- For automatic import, supply one JSON object per candidate containing `iptm` (0–1) and either `pae` or `predicted_aligned_error`. Check that the model, rank and seed match the PDB where applicable.
- For PAE input, the candidate PDB must have exactly two chains appearing in **binder → target** order in its `ATOM` records. Both axes of the PAE matrix must follow the observed binder residues, then the observed target residues, in coordinate order.
- If there are N observed residues across the two chains, the matrix must be N × N with finite, nonnegative entries. Check for missing residues and chain-order changes. Matrix size alone cannot identify a prediction. Renumbering residues or swapping the role selectors cannot repair a matrix in the wrong order.

### ProteinMPNN and file matching

The **designed-position NLL** measures how much support the model gives the amino acids at the positions being designed, given the structure. Lower values indicate greater model support. Avoid substituting a whole-complex `global_NLL` or `global_score`.

For batch import, use a CSV with the header `candidate_id,designed_positions_NLL` or an `mpnn.json` with those keys. If using `candidate_id,score_type,score`, set `score_type` to `designed_positions_NLL`. Supply one source per candidate.

- **Correct one row.** Select the candidate and open **Candidate confidence / MPNN… → Choose JSON…**. Enter the designed-position NLL in **ProteinMPNN score (optional)** and click **Apply**.
- **Attach JSONs to existing rows.** Go to **Import confidence JSONs… → Choose JSON folder…** or **Choose JSON files…**. Review the **Matched** rows and click **Apply selected**. Automatic import preserves existing manual assignments.
- **Resolve different file names.** Place a `candidate_map.csv` in the root of the candidate folder with the columns `candidate_id,pdb,confidence_json`. Give paths relative to that folder. When this file exists, it supplies the PDB list, so include every candidate you want to import.

Recheck the chain assignments and settings, then click **Compare batch**.

<a name="help"></a>

## 6. Troubleshooting

| Symptom | What to check |
| --- | --- |
| `py -3.12` works | Follow [method A](#setup-py) to check the version and Tk, then create the virtual environment. |
| PowerShell cannot find `py` | If Python 3.12 is installed, use the full path to its `python.exe` in [method B](#setup-path). This was the method used in the Windows verification. |
| Python 3.12 is missing or a different version appears | Check the executable path. If Python 3.12 is absent, install it with Tcl/Tk before continuing. |
| The Tk test window does not open | Check Tcl/Tk support in the selected Python 3.12 installation. Repeat the `-m tkinter` command for your method. Continue only after the window opens and you close it. |
| The app closes immediately or reports a missing module | Start the launcher from PowerShell to read the error. In the folder containing `requirements-v4.txt`, repeat the install command with the same `.venv` Python executable. |
| Only PDBs appear, or an ID is duplicated | Choose the common parent of the PDBs and supporting files. Resolve duplicate PDB IDs and import again. If the PDB is unique and only a supporting file is ambiguous, import the PDB and attach the verified input manually. |
| A chain error appears or Overlay and RMSD are unavailable | Verify chain names and roles. Target sequences must match exactly or the shorter one must match a unique contiguous segment of the longer one. At least 8 matched Cα pairs covering at least 80% of the longer target are required. Use separate views if the match is ambiguous. |
| PAE error | Check the prediction identity, chain order and observed residues against both matrix axes. If the pairing cannot be verified, clear the JSON and compare structures alone. |
| **Total (PS)** reads **Incomplete** | Select the row and read **Missing**. Check auxiliary inputs, the origin of the B-factors, reference contacts and target mapping. Leave missing values blank. |
| PS is available but Legacy is blank | Check all five inputs, the number of successful candidates and the range of raw contact scores. A single candidate cannot yield a Legacy total. |
| The comparison CSV will not save | Keep the candidates loaded, return to **V4 BinderBench** and save under a new name in a writable location. |

<a name="checks"></a>

## 7. Verification and sources

| Environment | Evidence |
| --- | --- |
| Verified on an existing Windows 11 installation | The SHA-256 of the downloaded ZIP matched the published checksum. We created a new `.venv` and opened the app by running `Launch_Protein_Studio.cmd` in PowerShell. |
| Verified by Windows Tk automation | The test passed paths to the file dialogs in code and compared the three synthetic candidates D1–D3. It then saved and reopened the CSV. All 12 numeric values shared with the [public sample CSV](./docs/assets/D1-D3_selected_columns.csv) matched. Import and CSV export also passed in a folder whose name contained spaces, Japanese and Korean characters. |
| Unverified | First-time installation on a clean Windows system, double-clicking the CMD file in File Explorer and completing the entire workflow by mouse, including file selection. |
| Reproduction for this guide | The released Tk application and V4 worker ran on Linux x86-64. An automated check supplied local paths to the file dialogs and exercised import, row switching, rotation, pLDDT off and on, CSV export, clearing and rerunning. Screenshots were captured with Tk 8.6. A second run with Python 3.12 reproduced the selected CSV values. |

The [public README](https://github.com/Sinoa0702/protein-studio) was checked against the [v0.2.12 release](https://github.com/Sinoa0702/protein-studio/releases/tag/v0.2.12) and the documents bundled at release time, including `README_KO.md`, `docs/Protein_Studio_Windows_Guide_KO.pdf`, `V4_ADAPTER.md` and `VALIDATION_KO.md`. The [online Korean guide (PDF, page 4)](./Protein_Studio_Windows_Guide_KO.pdf) includes the updated setup steps.

Further reading · [Python 3.12 on Windows](https://docs.python.org/3.12/using/windows.html) · [Tk test](https://docs.python.org/3.12/library/tkinter.html) · [PDB atom records](https://www.wwpdb.org/documentation/file-format-content/format33/sect9.html) · [AlphaFold output](https://github.com/google-deepmind/alphafold#alphafold-output) · [ProteinMPNN](https://github.com/dauparas/ProteinMPNN)
