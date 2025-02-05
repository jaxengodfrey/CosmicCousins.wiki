#### 5 Feb 2025
The most recent version of `showyourwork` (0.4.3) on `pip` pins the `snakemake` version to `7.15.2`, which conflicts with some versions of other packages like `pulp`. These package dependencies can be handled relatively easily in your local repo by downgrading to older versions of the conflicting packages. However, it's less straightforward to fix if you want the GitHub CI workflows to successfully build the paper. These issues have been solved in the main branch of the showyourwork repo, but haven't been released as a new version to pip. Therefore, to fix the GitHub workflow, I needed to make the workflow install showyourwork from the GitHub repo (not with pip) by specifying it with `showyourwork-spec` in the `.github/build.yml` file:

```yml
- name: Build the article PDF
        id: build
        uses: showyourwork/showyourwork-action@v1
        with:
          showyourwork-spec: git+https://github.com/showyourwork/showyourwork.git
        env:
          SANDBOX_TOKEN: ${{ secrets.SANDBOX_TOKEN }}
          OVERLEAF_EMAIL: ${{ secrets.OVERLEAF_EMAIL }}
          OVERLEAF_PASSWORD: ${{ secrets.OVERLEAF_PASSWORD }}
```

The build workflow still failed, but that was because the workflow action `showyourwork-action@v1` is out of date with the `showyourwork` main branch. To fix this, I needed to point toward the most recent showyourwork action commit, rather than the tagged version:

```yml
uses: showyourwork/showyourwork-action@295fa751a241b744a01e04db61b3586a3b9ac9c4
```

I had to clear the action cache in order for the second change to work. Currently, the build still fails, but that's because I haven't updated the Zenodo sandbox with the most recent data files.