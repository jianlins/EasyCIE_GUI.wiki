EasyCIE(GUI) is a rule-based clinical information extraction tool designed for non-NLP([natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing)) expert users. It a GUI wrapper on top of [EasyCIE](https://github.com/jianlins/easycie), an UIMA-based command line version that allows executing on servers.

## Downloads
The most recent compiled releases can be found at:
https://github.com/jianlins/EasyCIE_GUI/releases/download/v3.0.4/EasyCIE_3.0.4_SNAPSHOT_wo_jdk.zip

For archived versions, check this [GDrive](https://drive.google.com/drive/folders/0B0hTn1B4kXcPM2hOZDZwY2NOTG8?resourcekey=0-HCxPm8qS6ohgMkf516zhCw&usp=sharing) folder.


Although this GUI component is designed to be easily extensible for adapting different databases and wrapping other pipelines without hard coding, this wiki is mainly written as a user guide for EasyCIE(GUI).

## EasyCIE(GUI) functionalities
<img src="https://lh3.googleusercontent.com/9NaJIYuJsZzc-27QOHQsD-qRz_xuPkc8KIXo6EuMBckLNEk1REQ6Sk3MOKWcCUNMWrkSC-rlaZ8PqIE17znlTAEWSZ-bIZaHtO_H4mDJYFNWk4X6T7VsZaN0BJ98CD_B6hxvsUTWvNfBfwUd3TMdsY31kqWqScvE--pmvNoDzVAl6PtVGiKoinQkjBHy8nIHf9EUy_h9BQqzCM6RD_MJD4NEF61G-kEnPfNwCVyHoZnTELyTI0kNEEtFZ4VGcIQVecEiCpJRojHVsl9TJcBTkq9QXPITkrTRb8YBBi19Gh9-ynaZ3odSXCwuDvn2wIZUh96jX7tSRvLY8At7otuyuIn4np7ZCoAy_r1UsX0QmM3y04Wejw9YtjyXYvSq7dwXy58lZxZaVq31644WGO-U9IlIgOEcWCbDwGXMsG2Nl78nlf6rKYHNJ-jLw9Jkx507OrB-zodehgTVhEHe_DUuWlnj28_F1hVaYezpT-RV996TJNkA6o_VxRwm30gBi_CYaCLgC3WCW80zVjguq-HcFQfJbLsfiLLh2W3cmGuVEHs_doCXB0YbPn9vriGk0XufLsNDB-1ccK41Qpzp1OFKsKKkV3k0fu8kfzxW3lC4je3wrP36Udm1zXFw6u-8paZyU795y-kzl8LXmqxcH9gJJq4SfP0tl9Iq7-9NXREsSeB9=w1022-h728-no" height="364" width="511" >


* [Import](import): Import documents from files into database. Import [eHOST](http://ehostdoc.com/) or [Brat](http://brat.nlplab.org/) annotations as the reference standard. Import ontologies (https://github.com/Blulab-Utah/resource_ontologies)
* [RunEasyCIE](runeasycie): Execute the EasyCIE pipeline on imported data
* [Compare](compare): Compare the pipeline output between different version or against the imported reference standard. 
* [Debug](debug): Use a snippet of text to tackle the errors 
* [Export](export): Export the EasyCIE output into [eHOST](http://ehostdoc.com/), [Brat](http://brat.nlplab.org/) or UIMA [XMI](https://uima.apache.org/d/uimaj-2.4.0/tutorials_and_users_guides.html#ugr.tug.xmi_emf)format.

## EasyCIE NLP components
EasyCIE is under active development. The components are expanding rapidly. In the current released version, the built-in NLP pipeline includes the following components:
* [RuSH](https://github.com/jianlins/RuSH): an efficient, reliable, and easy adaptable rule-based sentence segmentation solution.
* [FastNER](https://github.com/jianlins/FastNER): a speed-optimized dictionary-based [name entity recognition](https://en.wikipedia.org/wiki/Named-entity_recognition) solution.
* [FastContext](https://github.com/jianlins/FastContext): an optimized Java implementation of the ConText algorithm (https://www.ncbi.nlm.nih.gov/pubmed/23920642).
* [FeatureInferenceAnnotator](https://github.com/jianlins/easycie/blob/master/src/main/java/edu/utah/bmi/nlp/ae/FeatureInferenceAnnotator.java): allows customizable conversion among UIMA types.
* [DocInferenceAnnotator](https://github.com/jianlins/easycie/blob/master/src/main/java/edu/utah/bmi/nlp/ae/DocInferenceAnnotator.java): allows to draw document level conclusion from mention level annotations using customizable rules.

## Configure your pipeline
All the components below are configurable through an excel file:
* [Configure FastNER](config-fastner)
* [Configure FastContext](config-fastcontext)
* [Configure FeatureInferenceAnnotator](config-featureinferencer)
* [Configure DocInferenceAnnotator](config-docinferencer)
* [Configure RuSH](https://github.com/jianlins/RuSH)

## Suggestions & Comments
If you have any issues, suggestions or comments regarding using EasyCIE, feel free to leave a messages in [issues](https://github.com/jianlins/EasyCIE_GUI/issues).

## Acknowledgement
Special thanks to [Danielle Mowery](https://scholar.google.com/citations?user=9UsT4OEAAAAJ&hl=en) for helping the [EasyCIE tutorial at ICHI2017](https://www.computer.org/csdl/proceedings/ichi/2017/12OmNBqdr6V). The tutorial material can be accessed from [here](https://drive.google.com/drive/folders/0B0hTn1B4kXcPM2hOZDZwY2NOTG8?usp=sharing).

All the demonstration examples are pulled from [MIMIC II demo dataset](https://physionet.org/mimic2/demo/). Thanks to PhysioNet for making this de-identified dataset publically available for free.
