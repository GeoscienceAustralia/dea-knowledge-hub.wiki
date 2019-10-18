## Get the repo and set-up the environment
These contributions are designed around working with the `develop` branch on both the dea-docs and dea-notebooks repos.

To build the environment for the docs and get the `develop` branch, run the following instructions:
```
git clone https://github.com/GeoscienceAustralia/dea-docs.git
cd dea-docs
conda create -c conda-forge -n deadocs --file requirements.txt
git checkout develop
```

## Conda environment
The above command creates a conda environment with all of the required packages for building the docs.
If you have errors when building the docs, check that you've activated the environment.

### Activate the environment
`conda activate deadocs`

### Deactivate the environment
`conda deactivate`

## Collect the dea-notebooks repository
`make fetchnotebooks`

This will pull the repository and check out the develop branch, which is the current working set of notebooks that the overhaul of the docs is designed around.
Note that this command can be used on the `master` or `develop` branch of the docs. 
When on the `develop` branch of dea-docs, it will pull the `develop` branch of dea-notebooks.
When on the `master` branch of dea-docs, it will pull the `master` branch of dea-notebooks.

This command will create the `notebooks` folder.
Inside the `notebooks` folder, you can work directly with the dea-notebooks repository, just like you would on the Sandbox or NCI.

## Build the docs
To test any changes you make to the Docs, you need to build and view a local copy of the website.
You need to be in the dea-docs folder for this to work (if in `notebooks`, move one folder up with `cd ..`)
Building is primarily handled through the `make command`:
* To build the website: `make html`
* To clear the built website: `make clean`

`Sphinx` can detect some changes within files and update the build through the `make html` command.
However, if you perform structural changes, these might not be detected, and you will need to run `make clean` before running `make html`.

Once the build is complete, you can view the website in your browser by typing
* `open _build/html/index.html` on Linux/Mac
* `start _build\html\index.html` on Windows

After rebuilding the docs, refresh the browser to see the changes.

## Known issues
`Sphinx` has stricter behaviours around converting mark-down text in notebooks to restructured text to be displayed as html pages.
For a list of known issues and solutions, see [known issues](https://github.com/GeoscienceAustralia/dea-docs/wiki/Known-issues)