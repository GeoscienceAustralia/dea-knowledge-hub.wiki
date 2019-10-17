## Get the repo and set-up the environment
```
git clone https://github.com/GeoscienceAustralia/dea-docs.git
cd dea-docs
conda create -c conda-forge -n deadocs --file requirements.txt
```

## Activate the environment
`conda activate deadocs`

## Deactivate the environment
`conda deactivate`

## Collect the dea-notebooks repository
This will pull the repository and check out the develop branch, which is the current working set of notebooks that the overhaul of the docs is designed around.
```
make fetchnotebooks
cd notebooks
git checkout develop
git status
```

If it has worked, the `git status` command should show that you're on the `develop` branch and are up-to-date with `origin`.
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