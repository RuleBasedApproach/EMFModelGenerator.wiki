# Welcome to the EMF Model Generator wiki!

### **News**: 
- On 12 June 2020: a new release (v 0.0.4)

- On 24 April 2020: a new release (v 0.0.3)

- On 12 April 2020: a new release (v 0.0.2)

Stay tuned: A new release with several options coming soon 

***
# **Installation Guide**
1. Please install the Eclipse Modeling Tool.
2. Install Henshin. To install Henshin, open Eclipse, go to Help -> Install New Software and insert the  following update site URLs: http://download.eclipse.org/modeling/emft/henshin/updates/release
3. Use the update site below to install our **EMF Model Generator** using the update manager in Eclipse (i.e., help->install new software): https://www.mathematik.uni-marburg.de/~nassarn/EMFModelGenerator/Release/


# **Use Guide**
It consists of two phases:

1. **Generating the model transformation system (MTS)** containing the generation grammars (Henshin rules and units) for a given meta-model (domain). For a given meta-model (domain), the MTS has to be generated only once. To generate MTS, _open  Eclipse, go to File -> New -> Other -> EMF Model Repair/Generation-> Derive EMF Generation Grammars (MTS)_. Then, select the meta-model from the registry. The output is an Eclipse plug-in containing the corresponding model transformation system. 

2. **Generate a valid EMF model**: First, run the generated Eclipse plug-in, which contains the corresponding MTS, e.g., by starting a new Eclipse instance via Run As -> Eclipse application. After that, you are able to use the tool to generate  valid EMF models. For now, do a right-mouse-click on an element of the instance model (opened by the EMF editor), and then you will get several generation options as follows:
* Generate a valid model (randomly): The user specifies the minimum of model elements (i.e., nodes and edges) to be created. The input is an EMF model (which may consist of one root node), and the output is a valid EMF model. 
* Generate a valid model (by node type): The user specifies a node
type and the minimum number of nodes of this type that shall be created. The input is an EMF model (which may consist of one root node), and the output is a valid EMF model. 
* Generate a valid model (by edge type): The user specifies a (non-containment) edge type and the minimum number of edges that shall be created of this type. The input is an EMF model (which may consist of one root node), and the output is a valid EMF model. 
* Increase model size (additionally): The user specifies the minimum of model elements (i.e., nodes and edges) to be created. The input is an EMF model (which may consist of one root node), and the output is an EMF model that obeys upper bounds. 
* Trim a model:  The input EMF model is trimmed to obey upper bounds.





# **Evaluation Artifacts**
To download the evaluation artifacts, please use the following link: [https://github.com/RuleBasedApproach/EMFModelGenerator/](https://github.com/RuleBasedApproach/EMFModelGenerator/)




