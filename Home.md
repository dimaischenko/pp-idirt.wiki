Load data for interested experiment from specified file to object of type «mqexp»

`cur.exp <- mqexp(file = "data/idirt/s_24_new.csv", "12")`

Generate report for specified «mqexp» object. Template for report [exp-report.Rnw](https://github.com/dimaischenko/pp-idirt/blob/master/sweave/exp-report.Rnw)

`generate_report(cur.exp, wdir = "rep/1a")`

Convert «mqexp» object to «affinity» object. Apply some filtration. 

* __minpeps__: minimal number of peptides to consider a protein
* __avalue__: which value we should use to affinity calculation
* __use.normalized__: boolean flag which speciefied Normalized or not H/L values we will use.


`cur.aff <- affinity(cur.exp, minpep = 3, avalue = "H/(H+L)",
                    use.normalized = T)`