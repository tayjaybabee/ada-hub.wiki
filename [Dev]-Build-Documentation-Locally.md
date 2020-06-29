If you want to get a look at the docs for AdaHub but you don't have network access or would just rather access it locally do the following.

> **Please Note:**
>     _The instructions found on this page of the AdaHub Wiki are mainly for developers, or the overly curious. One can find (once a stable release occurs) the most up-to-date, accurate, and complete documentation for the latest stable release on ReadTheDocs, Inspyre.tech, and this very wiki. The most likely common use of these instructions would be if you wanted to preview the documentation on changes you just made locally._

1. `pip3 install sphinx sphinx-autoapi sphinx-rtd-theme`
2. `cd PROJECT_ROOT/docs`
3. `make html`

> **Note:**
>    _If you've followed the instructions up to now you should have a directory in your PROJECT_ROOT/docs directory called \_build. If this is the case, your 'make html' command was a success. The final steps are some instruction on one of -many- possible ways to quickly, and easily view your newly built documentation_

4. `cd _build/html`
5. `BROWSER_PROG index.html`
_

    