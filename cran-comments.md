# Test environments
* local OS X install, R 3.1.2
* ubuntu 12.04 (on travis-ci), R 3.1.2
* win-builder (devel and release)

## 17-12-26 v0.1.9
-------------------
This is an update of the package PortalHacienda.

Changes:
- Fixed the HTTP 521 failures reported for the Get() example and Tutorial.Rmd.
- Get() and Search_online() now report connection failures and unsuccessful HTTP responses.
- Get(detail = TRUE) preserves the downloaded series if the optional metadata lookup fails.
- The runnable examples and tutorial work offline using attributed historical data from Argentina.

Test environments:
- local macOS (x86_64), R 4.6.1
- R CMD check --as-cran with remote incoming checks enabled through cloud.r-project.org

R CMD check results:
0 errors | 0 warnings | 1 note (local HTML Tidy too old to validate the HTML manual)

The incoming feasibility checks, examples, vignette rebuild, and PDF manual check passed.


## 17-04-26 v0.1.8
-------------------
This is an update of the package PortalHacienda.

Changes:
- Added Language field to DESCRIPTION to fix HTML validation issue.
- Updated documentation to remove deprecated @docType package.
- Minor documentation improvements.

Test environments:
- local macOS
- win-builder (devel)

R CMD check results:
0 errors | 0 warnings | 1 note (unable to verify current time)


## 14-10-20 v0.1.7b
-------------------
- resubmitting due to package not passing because of 2 NOTES.
- NOTE 1 because I tested class == , now replaced with "inherits" as suggested
     Found if() conditions comparing class() to string:
- Corrrected Invalid URL in the badge 
     URL: https://www.tidyverse.org/lifecycle/#experimental (moved to https://lifecycle.r-lib.org/articles/stages.html#experimental)


## 14-10-20 v0.1.7
-------------------
- The package was removed because it depends on timetk, which was archived but is now again on CRAN.
- Minor correction: Lazydata = FALSE to remove note.
- There is now a NOTE when testing for Windows Server:
* checking for detritus in the temp directory ... NOTE Found the following files/directories:
  'lastMiKTeXException'. However, I can't neither understand the cause of this note, nor reproduce it locally. 


## 14-10-20 v0.1.6
-------------------
- Fixed: httr::GET timeout was not handled properly, resulting in random errors.
  API (random) timeouts are now properly handled with purrr::safely. 
  I think this is why the package was removed:
  
  << v0.1.5 was removed from CRAN because of that problem:
   Error: processing vignette 'Tutorial.Rmd' failed with diagnostics:
    Timeout was reached: [apis.datos.gob.ar] Operation timed out after 154 milliseconds with 0 bytes received
    --- failed re-building ‘Tutorial.Rmd’ >>


## 10-10-20
------------
- Updated another Zenodo URL in README.md (Sorry, had missed that one in the last submit)

Thanks, we see:
   Found the following (possibly) invalid URLs:
     URL: http://doi.org/10.5281/zenodo.3893947 (moved to 
https://doi.org/10.5281/zenodo.3893947)
       From: README.md
       Status: 200
       Message: OK
Please change http --> https, add trailing slashes, or follow moved 
content as appropriate.
Please fix and resubmit.

