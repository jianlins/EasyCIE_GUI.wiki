EasyCIE(GUI) is a rule-based clinical information extraction tool for non-NLP([natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing)) expert users. It a GUI wrapper on top of [EasyCIE](https://github.com/jianlins/easycie), an UIMA-based command line version that allows executing on servers.

## Downloads
The most recent compiled releases can be found at:
https://drive.google.com/drive/folders/0B0hTn1B4kXcPM2hOZDZwY2NOTG8?usp=sharing

Although this GUI component is designed to be easily extensible for adapting different databases and wrapping other pipelines without hard coding, this wiki is mainly written as a user guide for EasyCIE(GUI).

## EasyCIE(GUI) functionalities
<img src="https://lh6.googleusercontent.com/L6kpOrQimRAW8ZFr7qKLI7ot31QJPVBfnqBpG9SqvdHMeRSQxQyZ0eV_K0DCbbhAQXRg7Wn-=w1600-h794-rw" height="364" width="511" >


* [Import](import): Import documents from files into database. Import [eHOST](http://ehostdoc.com/) or [Brat](http://brat.nlplab.org/) annotations as the reference standard. Import ontologies (https://github.com/Blulab-Utah/resource_ontologies)
* [RunEasyCIE](runeasycie): Execute the EasyCIE pipeline on imported data
* [Compare](compare): Compare the pipeline output between different version or against the imported reference standard. 
* [Debug](debug): Use a snippet of text to tackle the errors 
* [Export](export): Export the EasyCIE output into [eHOST](http://ehostdoc.com/), [Brat](http://brat.nlplab.org/) or UIMA [XMI](https://uima.apache.org/d/uimaj-2.4.0/tutorials_and_users_guides.html#ugr.tug.xmi_emf)format.

## EasyCIE NLP components
EasyCIE is under active development. The components are expanding rapidly. In the current released version, the built-in NLP pipeline includes the following components:
* [RuSH](https://github.com/jianlins/RuSH): an efficient, reliable, and easy adaptable rule-based sentence segmentation solution.
* [FastNER](https://github.com/jianlins/FastNER): a speed-optimized dictionary-based (name entity recognition)[https://en.wikipedia.org/wiki/Named-entity_recognition] solution.
* [FastContext](https://github.com/jianlins/FastContext): an optimized Java implementation of the ConText algorithm (https://www.ncbi.nlm.nih.gov/pubmed/23920642).
* [FeatureInferenceAnnotator](https://github.com/jianlins/easycie/blob/master/src/main/java/edu/utah/bmi/nlp/ae/FeatureInferenceAnnotator.java): allows customizable conversion among UIMA types.
* [DocInferenceAnnotator](https://github.com/jianlins/easycie/blob/master/src/main/java/edu/utah/bmi/nlp/ae/DocInferenceAnnotator.java): allows to draw document level conclusion from mention level annotations using customizable rules.

## Configure your pipeline
All the components below are configurable through an excel file:
* [Configure FastNER](https://github.com/jianlins/FastNER)
* [Configure FastContext](https://github.com/jianlins/FastContext)
* [Configure FeatureInferenceAnnotator](https://github.com/jianlins/easycie/blob/master/src/main/java/edu/utah/bmi/nlp/ae/FeatureInferenceAnnotator.java)
* [Configure DocInferenceAnnotator](https://github.com/jianlins/easycie/blob/master/src/main/java/edu/utah/bmi/nlp/ae/DocInferenceAnnotator.java)
* [Configure RuSH](https://github.com/jianlins/RuSH)




