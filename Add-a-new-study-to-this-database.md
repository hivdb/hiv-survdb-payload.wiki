## Steps for adding new study

### Step 1. Add article and dataset metadata

Edit `tables/articles.csv`, add a new line for the study. Then edit `tables/datasets.csv`, add new line(s) of datasets.


### Step 2. Add FASTA sequences and isolate metadata

The new FASTA file should be save at `sequences/{lowerCaseRefName}-seq.fas` and `sequences/new/{lowerCaseRefName}-seq.fas`. The later one is necessary for the study to be added incrementally. Each sequence should follow this naming convention: `{PseudoName}.{YYYY-MM-DD}.PtID{PtID}`. The sequence headers will be displayed in CPR results - Bob likes to have PseudoName first and IsolateDate second; the PtID is required by the scripts.

Create a new CSV file at `tables/isolates.d/{lowerCaseRefName}-iso.csv`. You can also create the file by querying HIVDB using this command from [hivdb/hiv-survdb][hiv-survdb]:

```bash
make reflist=path/to/reflist.csv import-from-hivdb
```

Below is an example of minimal format of `reflist.csv`. It must includes two columns: `ref_name` and `ref_id`.

```csv
ref_name,ref_id
Huruy15,2232
```

### Step 3. Run batch CPR

Run this command from [hivdb/hiv-survdb][hiv-survdb], it will run batch CPR and save CPR links into `payload/suppl-tables/cpr_POL_new.txt`.

```bash
./scripts/batch_cpr.sh
```

### Step 4. Make CPR URL to human-readable

By default, the CPR URLs are not human-readable and is risk to be deleted when we removes old reports from S3. We can move them to human-readable URLs using this command from [hivdb/hiv-survdb][hiv-survdb]:

```bash
make sync-cpr-urls
```

This command will create a file at `suppl-tables/dataset_cpr_urls_new.csv` which includes all new readable URLs. You can use this CSV file to update `tables/datasets.csv` if you are unable to figure out the URL patterns.

**TODO: Step 3 and 4 can be merged in the future.**

### Step 5. Synchronize CPR results into `payload/`

Use this command from [hivdb/hiv-survdb][hiv-survdb] to synchronize all CPR Excel spreadsheet into this repository:

```bash
make sync-from-cpr
```

[hiv-survdb]: https://github.com/hivdb/hiv-survdb