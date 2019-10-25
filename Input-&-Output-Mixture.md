# Input

Mixture need a specific input format to success. The expression data will be the following DataFrame:

![entrada mixture](https://user-images.githubusercontent.com/27316184/67534591-3aea9680-f6a5-11e9-8fb6-273cac3bc9da.jpg)

If you load expression matrix with xlsx or xls, the file should be the following structure:

- The first column will be **Gene symbol**
- The other columns will be patients
- The table should be in the first sheet

![entrada2 mixture](https://user-images.githubusercontent.com/27316184/67534772-1cd16600-f6a6-11e9-8acc-6729ec1ff0ec.jpg)

# Output
Mixture provide two way to see result.
The first Mixture return two Data Frame (Result, P Values) For More information about this [click here](https://github.com/MsMatias/MixturePy/wiki/Mixture).

The second way is a output file with xlsx format. This have the following apperanceMixture provide thw way to see result:

We file have 5 sheet:
- Absolute
- Proportions
- Metrics
- Pvalues
- UsedGenes

### Abolute
![salida_absolute_mixture](https://user-images.githubusercontent.com/27316184/67535151-bb11fb80-f6a7-11e9-8c80-59af92febc9e.jpg)

### Proportions
![salida_proportions_mixture](https://user-images.githubusercontent.com/27316184/67535299-6458f180-f6a8-11e9-92ce-6cb92b88f03c.jpg)

### Metrics
![salida_metrics_mixture](https://user-images.githubusercontent.com/27316184/67535298-6458f180-f6a8-11e9-8cd8-7ebd22d156e7.jpg)

### P Values
![salida_pvalues_mixture](https://user-images.githubusercontent.com/27316184/67535302-64f18800-f6a8-11e9-9aef-147c9658ecb4.jpg)

### Used Genes
![salida_usedgenes_mixture](https://user-images.githubusercontent.com/27316184/67535301-64f18800-f6a8-11e9-8f93-4e0db6e4a871.jpg)