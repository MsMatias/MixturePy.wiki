**Mixture function**

``result, pValues = Mixture (X, Y, cores = 1, iter = 100, nameFile = 'output')``

**Name:** Mixture

**Arguments:**
* **X:** Pandas DataFrame of signature
* **Y:** Pandas DataFrame of expression
* **cores:** Number of cores will work (Default = 1)
* **iter:** Number of permutation samples (Default = 100)
* **nameFile:** Name of output file xlsx (without format) (Default = 'output'). 

If you don't put a name Mixture will not generate result file.
Example:
> nameFile = ''

**Return:**
* **result:** 
  * result.Subjects[0].MIXabs[0]: Abosolute DataFrame
  * result.Subjects[0].MIXprop[0]: Proportions DataFrame
  * result.Subjects[0].ACCmetrix[0]: Matrics DataFrame
* **pValues:** pValues DataFrame