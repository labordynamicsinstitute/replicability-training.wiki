# Standard regression table

| | Package | Command |
|-|---------|---------|
| Stata | [estout](http://repec.org/bocode/e/estout/estout.html) | `eststo`, `estout`, etc.|
| R | various ||
| Matlab | native | [`writetable`](https://www.mathworks.com/help/matlab/ref/writetable.html)?|

# Post-processing regression output in programming language

Sometimes, you want to treat regression output as data.

| | Package | Command |
|-|---------|---------|
| Stata | [regsave](http://fmwww.bc.edu/repec/bocode/r/regsave.html) | `regsave`|
| R | various ||
| Matlab | ? | |


# Arbitrary data to Excel

This is useful if the data needs to be combined in non-standard ways that are easy to do in Excel, but hard to program in other languages.

| | Package | Command |
|-|---------|---------|
| Stata | native | `putexcel` in combination with `r()` or `e()`|
| R | [`writexl`](https://cran.r-project.org/web/packages/writexl/index.html) | [`writexl::write_xlsx()`](https://docs.ropensci.org/writexl/reference/write_xlsx.html)|
| R | [`openxlsx`](https://cran.r-project.org/web/packages/openxlsx/index.html) | [`openxlsx::write.xlsx()`](https://ycphs.github.io/openxlsx/reference/write.xlsx.html) |
| Matlab | native | [`writematrix`](https://www.mathworks.com/help/matlab/ref/writematrix.html)| 

## Examples

### Stata

```
// run gmm model
use http://www.stata-press.com/data/r13/auto
gmm (mpg - {b1}*weight - {b2}*length - {b0}), instruments(weight length)
matrix b = e(b)'
// prepare sheet
putexcel set myresults, sheet("GMM Results")
// write out results
putexcel B1 = "Coefficients"
putexcel A2 = matrix(b), rownames nformat(number_d2)
```

The resulting Excel sheet 
[myresults.xlsx](https://github.com/labordynamicsinstitute/replicability-training/files/12752468/myresults.xlsx) looks like this:

|  | Coefficients| |
|-- | --| -- |
|b1 | _cons | 0.00 |
|b2 | _cons | -0.08|
|b0 | _cons | 47.88|


An Excel formula could now collect specific coefficients across multiple regressions into a summary table, possibly easier than to program it in Stata.

## Notes

### R

There is also a [`xlsx`](https://cran.r-project.org/web/packages/xlsx/xlsx.pdf) package, but it has a Java dependency, which is not as robust cross-platform. 

# Saving a figure


| | Package | Command |
|-|---------|---------|
| Stata | native | `graph export`|
| R | native, `ggplot2` | `png()`, [`ggsave()`](https://ggplot2.tidyverse.org/reference/ggsave.html) |
| Matlab | native | [`saveas(fig,filename)`](https://www.mathworks.com/help/matlab/ref/saveas.html)|

