## General workings

- https://qooxdoo.org maps to the GitHub Page of https://github.com/qooxdoo/qooxdoo.github.io, which is built from the master branch
- "qooxdoo.github.io" is a "magic" repo name which is the base from which the GitHub pages of all other repositories in the qooxdoo GH organization can be accessed in the form of `qooxdoo.github.io/<repo name>`
- the `qooxdoo.*` domains are hosted at <https://regfish.de> and administered by <tobi@oetiker.ch>
- to connect a website with a qooxdoo DNS name, the name must be added to the dns at regfish and its name must be written into  `CNAME` file residing on the docroot of the website.

## Redirection

- 404.html: 

## Resources

- https://anmonteiro.com/2015/08/custom-subdomains-in-github-project-pages/