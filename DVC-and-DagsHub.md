<html>
<body>
<!--StartFragment--><h2>Data Version control (DVC)</h2>
<ul>
<li>remote server for versioning.</li>
<li>Documentation link : <a href="https://dvc.org/doc">Home | Data Version Control · DVC</a></li>
<li>The DVC is tightly integrated to GitHub, so that version controls becomes easier, please note that the .git and .dvc should be aligned in the same path, thus the control becomes easier.</li>
<li>Tools of the MLops to host in remote server.
<ul>
<li>DVC : data version control
<ul>
<li>Open source tool to control the versions of data.</li>
<li>More necessary in the data ingestion.</li>
</ul>
</li>
<li>DagsHub :</li>
</ul>
</li>
</ul>
<h3>DVC Vs GitHub</h3>

DVC | GitHub
-- | --
- Controls the versions of data and models we used | - Controls the versions of code


<pre><code class="language-python">dvc add &quot;file to be tracked&quot;  # this code generates two files : 1..gitignore, 2. file_.txt.dvc, this both file will be tracked either by dagshub or github
dvc pull # to confirm that nothing is changed in the remote
dvc pull -r origin # used to fetch the uploaded data in the dagshub
dvc push -r origin # for pushing the changes made in the local
git push origin main
</code></pre>
<!-- notionvc: 4ad0827f-86d5-4efc-99a0-6cfc5815add8 --><!--EndFragment-->
</body>
</html>## Data Version control (DVC)

- remote server for versioning.
- Documentation link : [[Home | Data Version Control · DVC](https://dvc.org/doc)](https://dvc.org/doc)
- The DVC is tightly integrated to GitHub, so that version controls becomes easier, please note that the .git and .dvc should be aligned in the same path, thus the control becomes easier.
- Tools of the MLops to host in remote server.
    - DVC : data version control
        - Open source tool to control the versions of data.
        - More necessary in the data ingestion.
    - DagsHub :

### DVC Vs GitHub

| DVC | GitHub |
| --- | --- |
| - Controls the versions of data and models we used | - Controls the versions of code |

```python
uv add dvc  # bringing in the package to our working environment
dvc init    # intialising the dataversion control system
dvc init --no-scm    # DVC is tightly integrated with SCM (like Git) by default. If the dvc init doesn't work we can opt this option

dvc add "file path to your data to be versioned, exact file"  
git add "your file name".text.dvc    # now this .dvc is tracked but not the whole dataitself
git add "your datafile path"/.ignore
git add .gitignore demo.txt.dvc
```

Never put the data within .dvc file, as the .dvc is in git ignore, thus it might not be tracked.

The files added to dvc will be ignored by git as these are already tracked by dvc firstly, secondly these files are then added to .gitignore thus they are not tracked.

Once the dvc is initialized and add for tracking then a unique hash key is generated to map the version of data.

- This hashkey is stored within the .dvc/cachce/”your hash key”

Currently the data and its versions are store in local system, however this location can be changed to cloud if needed.

Different versions of data are managed by allocating unique hashkeys to each version, these are stored in the .dvc/cache

- How to change the versions of data ?

```python
# In terminal 
git checkout "your hash id"    # now the git version of the has id is restored, however the data version wont change, so use the below command
dvc checkout                # this changes the data-version with respect to the specific

## move to file location where the data was present
dvc checkout
```

## DagsHub

- Remote repository : open source.
- MLflow hosted in remote.
- This could be connected with github, gitlab, bitbucket repositories
- Allows upto 10 GB of data-storage.

**Github vs Dagshub**

| Aspect | GitHub | DagsHub |
| --- | --- | --- |
| 1. Core Purpose | source code hosting & collaboration & version control | Version control of data science & ML project management. |
| 2. Versioning Scope | Tracks only code changes via Git. | Tracks code + datasets + models (Git + DVC). |
| 3. Experiment Tracking | Not built-in; needs tools like MLflow or Weights & Biases. | Built-in experiment tracking with dashboards, metrics, and comparison of runs. |
| 4. Model Registry & Data Hosting | No model registry, limited large file handling. | Has model registry + large dataset support out-of-the-box. |
| 5. ML Integrations | CI/CD workflows, third-party ML integrations required. | Native integrations with DVC, MLflow, and pipelines for ML lifecycle. |

```python
dvc add "file to be tracked"  # this code generates two files : 1..gitignore, 2. file_.txt.dvc, this both file will be tracked either by dagshub or github
dvc pull # to confirm that nothing is changed in the remote
dvc pull -r origin # used to fetch the uploaded data in the dagshub
dvc push -r origin # for pushing the changes made in the local
git push origin main
```