Below are a few examples of some of the Use Case workflows we are using:

## Basic Use Cases

The standard use case for the DMPHub system is to register/update a DMP and server up the DMP ID landing page.

![](https://github.com/CDLUC3/dmphub/blob/main/docs/dmphubusecases.png)

## FAIR Island project 

The [FAIR Island project](https://fairisland.org/) will be using the [DMPTool](https://dmptool.org/) to allow researchers to create Data Management Plans. The DMPTool registers the DMP metadata once it has been approved. The DMPHub contacts EZID to register a new DMP ID (aka DOI) which then gets passed back to the DMPTool.

![](https://github.com/CDLUC3/dmphub/blob/main/docs/1_networked_dmp_workflows.png)

When the user updates their DMP within the DMPTool, the updated metadata is sent to the DMPHub.

![](https://github.com/CDLUC3/dmphub/blob/main/docs/2_networked_dmp_workflows.png)

Future development: The DMPHub can communicate with systems like the PID Graph (via EventData) to find new related identifiers for a DMP. It could then update the original creator of the DMP (in this case, the DMPTool)
![](https://github.com/CDLUC3/dmphub/blob/main/docs/3_networked_dmp_workflows.png)