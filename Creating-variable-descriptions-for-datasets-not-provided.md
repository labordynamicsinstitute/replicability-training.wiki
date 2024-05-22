Authors should provide a codebook or dataset description, precise enough that future replicators, obtaining purportedly same data from a source, can verify plausibility of such provision. It is acceptable to point to codebooks or otherwise clear descriptions provided by the data source.

> When creating a codebook, authors should be aware that summary statistics may be subject to confidentiality protection. This is unlikely to be relevant for commercial datasets, but is very likely for administrative data. Editing of codebooks for this purpose, or modification of the data before creation of the codebook, is acceptable.

## Codebooks

### Stata

```
codebook
```

Example:

```
. sysuse auto
(1978 automobile data)

. codebook

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
make                                                                                                                                                                                                       Make and model
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

                  Type: String (str18), but longest is str17

         Unique values: 74                        Missing "": 0/74

              Examples: "Cad. Deville"
                        "Dodge Magnum"
                        "Merc. XR-7"
                        "Pont. Catalina"

               Warning: Variable has embedded blanks.
...
```

### R

Multiple packages can be used. The following describes the use of [`codebook`](https://cran.r-project.org/web/packages/codebook/readme/README.html).

```
library(haven)
library(codebook)
library(rmarkdown)
# various additional dependencies
new_codebook_rmd() # will generate a new Rmarkdown file called `codebook.Rmd`
# edit the codebook.Rmd to your liking
render("codebook.Rmd") # will generate an HTML codebook
``` 

