Welcome to the storm-python-topology wiki!
This topology will demo you on how to use spring based wrapper over the Apache Storm and how to use multilang feature of storm.
In this project, we are using python bolt which is taking input from java spout and sending output to java bolt.
Please note, this topology is designed to work with storm local cluster.

Before, running you have to download the apache storm 1.2.2 version, set it as env variable in the system and then run below command.

**storm jar uber-storm-python-topology-0.0.1-SNAPSHOT.jar com.bny.ppe.runner.LocalTopologySubmitter storm-python-context-multi.xml stormPythonTopology**

where storm-python-context-multi.xml represents spring application context which contains all the topology component definition and last argument is the topology name. It should match with the topology name specified in the context file.

