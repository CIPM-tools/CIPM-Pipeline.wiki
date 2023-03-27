On this page, we provide additional information on quantifying the equality of two models within the PCM (Palladio Component Model) universe. We use the Jaccard Coefficient (https://en.wikipedia.org/wiki/Jaccard_index) as a metric and define sophisticated equality criteria to be able to apply the JC. We used the described approach in the following papers:

**2023**: [TODO]

**2021**: David Monschein, Manar Mazkatli, Robert Heinrich, and Anne Koziolek; [Enabling consistency between software artefacts for software adaption and evolution]( https://sdqweb.ipd.kit.edu/publications/pdfs/Monschein_ICSA21.pdf).

## General
Since the models are sets of elements, we can also perform intersection and union operations on them. For that, we need to define criteria that indicate whether two elements of the same type are equal. Therefore, we included all model properties in the matching criteria that could potentially influence its behavior during simulations. In particular, references to other model elements are checked by delegating the equality evaluation to the criteria defined for the referenced type. Consequently, it is ensured that the final JC incorporates the structure and the interconnection of different models. The approach is described in more detail below along with the associated code.

## PCM System Model Comparison

## PCM Allocation & Resource Environment Model Comparison