# Need for this

All clubs in NITK need to create certificates for multiple reasons, these certificates consist of a base template over which some information needs to be filled in. Creating 30-40 certificates manually can be quite monotonous. This repo aims to automate this boring task. 

## **Basics of Photoshop**

A .psd file is basically the Photoshop file which we need to interact with. Photoshop images consist of several layers. These can be individual layers of layers part of groups. A simple parallel could be an XML file which is basically an hierarchical set of nodes. A .psd file is also a hierarchical set of layers

## Logic

Our code interacts with these layers and we basically just print data into which ever layer we want. 
Eg : To print "My name is Harsh" we can follow the following steps
Create 2 layers namely base text and name 
Base text : My name is and name would be Harsh in this case, we can now feed data to the "name" layer and can print whatever name we want to do


## Requirements

* Photoshop
* .psd file which we need to mass produce
* Python library called "pywin32"


## Future Work and Known Issues

* Text Alignment : Need to figure out how to autosize layers to ensure we don't have Text Overlapping each other or too much Space
* Adding SIG Logos dynamically : Currently the code only can fill in the Text Layers, need to see if we can SIG wise logos dynamically or we'd need to run this script for each SIG's template 
* Email Functionality : Mailing these generated certificates to kids automatically, sounds like a pain to attach and mail individually
