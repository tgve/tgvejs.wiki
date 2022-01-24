### npm front end

To run the front end only without needs for the backend, having cloned
the repo:

``` js
npm i # or yarn
# and run
npm start
```

<script type="text/javascript">
npm i # or yarn
# and run
npm start
</script>

The frontend is a
[`create-react-app`](https://create-react-app.dev/docs/getting-started/)
(CRA) so all the standard commands of CRA applies.

## Hosting your own copy of the app using GitHub Pages

1.  Create repo from this
    [template](https://github.com/layik/eatlas-template)
    <img width="100%" style="border:1px solid" alt="create repo from template" src="https://user-images.githubusercontent.com/408568/109291248-a8ba4b80-7820-11eb-9054-5b8fb6f38f82.png">

2.  Edit the data URL in gh-pages.yml with
    [URL](https://github.com/layik/eatlas-template/blob/main/.github/workflows/gh-pages.yml#L34)
    of your dataset. So replace
    `https://raw.githubusercontent.com/layik/eatlas-data/main/casualties.csv`
    with your data URL.

3.  Once first actions build is finished, a `gh-actions` is built,
    enable gh-pages by assigning branch `gh-pages` and `root` as the
    directorry as shown below:
    <img width="100%" style="border:1px solid" alt="setup github pages" src="https://user-images.githubusercontent.com/408568/109220743-39f1d980-77b1-11eb-9bd0-4b5e183854d5.png">

Your new repository’s github pages URL would be:
`https://OWNER.github.io/NEW_REPO`.

What did we do? The repo you setup has a branch called `gh-pages` which
github uses to serve. The “actions” in the template generates a
production ready app which pulls data from the link added in step (2).
The following screenshot shows a repo with owner “layik” and repository
name “eAtlas”. Your new instance will replace these two values with your
repository obtained from GitHub APIs.

<blockquote>

Remember it takes time for the new github pages to load. This is
entirely dependent on GitHub’s internal workflows.

</blockquote>

From version `1.1.0-beta.0`, you can also separate your data from your
geometry. Thus the `defaultURL` and `geographyURL` can be used to fetch
a CSV and separate geography respectively. For more about these
variables see above section.

Examples of how this is done is the `eAtlas` repo itself, a project
called SaferActive web app part of research carried out at ITS,
University of Leeds and the template repo as well.

<img width="100%" alt="guide-shot" src="https://user-images.githubusercontent.com/408568/108049506-44d59d00-7040-11eb-9f4e-0a083829bfa5.png">
