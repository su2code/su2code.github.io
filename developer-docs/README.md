# Developer documentation

The developer guides and website tools live in this repository. The generator reads an SU2 checkout to produce configuration, output, error and migration references and copies selected notes from the source tree. It stages the site without changing either checkout.

To build locally, install Python 3.8+, Git, Ruby and Bundler versions specified by the website, Doxygen and Graphviz, and install the locked gems. From the website root, run:

```sh
python3 developer-docs/tools/build_docs.py --su2 /path/to/SU2 --site . --build-dir /path/to/empty-build --baseurl /SU2
```

The build directory must be separate from both source trees. The build runs the Python tests, generates the references and Doxygen, builds Jekyll and checks the result. To run the Python tests alone:

```sh
SU2_SOURCE=/path/to/SU2 python3 -m unittest discover -s developer-docs/tools
```

The `Publish Website` workflow runs the same build on `master` and deploys the result, so that the generated pages exist on the live site. It needs the GitHub Pages source set to "GitHub Actions" and the repository variable `PUBLISH_WEBSITE` set to `true`.

Edit the guides in `developer-docs/pages`; generated pages are built from SU2 and should not be edited directly. The documentation checks workflow builds a preview with the SU2 documentation branch and records the revisions used; switch it to SU2 develop after the source corrections in SU2 PR #2992 merge. External links and numerical convergence are not checked.
