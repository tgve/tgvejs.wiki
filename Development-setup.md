## tvge/app repository

What did we do? The repo you set up has a branch called `gh-pages` which
GitHub uses to serve. The GitHub Actions workflows generate a
production-ready app which pulls data from the link added in step (2).
The following screenshot shows a repo with owner “layik” and repository
name “eAtlas”. Your new instance will replace these two values with your
repository obtained from GitHub APIs.

<blockquote>

Remember it takes time for the new GitHub Pages to load. This is
entirely dependent on GitHub’s internal workflows.

</blockquote>

From version `1.1.0-beta.0`, you can also separate your data from your
geometry. Thus the `defaultURL` and `geographyURL` can be used to fetch
a CSV and separate geography respectively. For more about these
variables see above section.

<img width="100%" alt="guide-shot" src="https://user-images.githubusercontent.com/408568/108049506-44d59d00-7040-11eb-9f4e-0a083829bfa5.png">
