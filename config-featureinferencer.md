## Feature Inferencer Rule
Feature Inferencer is used to convert an annotation to anther annotation type based on its feature values.
A Feature Inferencer rule consists of 3 components:
1. Conclusion annotation type: if the rule is match, what type of annotation should be converted to.
2. Source annotation type: what anntation type should be looked for
3. Feature value pairs: Specify the conditions by listing the features and corresponding values 

### Examples:
 * NegatedConcept	Concept	Negation:negated
<p>
This rule means if any annotation with the type of "Concept" has a "negated" value of the feature "Negation", convert this annotation to "NegatedConcept" type.