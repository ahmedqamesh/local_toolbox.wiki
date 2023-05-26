Partial Reconfiguration (partial reconfiguration) is becoming more and more common in today's FPGA applications. This tutorial is an example to illustrate the operation process of partial reconfiguration.<br>
The vivado version used here is 2020.2.<br> 
1. Decide which module you need to treat as a **Reconfiguration Module** and replace it with **another module**.
* **In our example**: we replaces **_shif_led_right_** (RM) with **_shif_led_left_**.
> **A Reconfigurable Module (RM)** is the netlist or HDL description that is implemented within a reconfigurable partition.
2. Start the configuration of Partial Reconfiguration<br>
a. First open the project and add one of the Reconfiguration Modules to the project. <br>
b. Choose to add all the modules to the project.<br>
c. Select **Tools**->**Enable Dynamic Function eXchange**.<br>
<p align="center"><img width="500" height="400"  src="https://github.com/ahmedqamesh/local_workspace/assets/8536649/af3c4aef-216e-4667-bbcb-9b992e0dbabf"></p>
Vivado will generate a warning that this step cannot be undone.<br>

* The project now is a DFX project, which means that it allows for the reconfiguration of modules within an active design. 

3. Define the top module using a block design (mopshub_reconfig) .<br>
a. An HDL wrapper and its output product must be generated.<p align="center"><img src="https://github.com/ahmedqamesh/local_workspace/assets/8536649/b4715e33-d088-4c76-9b6c-3b7cea37cec5"></p>
b. Select the (RM) module (**shif_led_left**) within the block designand right click. Select **Create hierarchicay** (we call it here **partition**).<br>
c. Validate the block design.<br>
d. Select the hierarchical block and right click. Select **Create Block Design Container** (we call it here **shift_left**).<br> 
* This will convert the hierarchical block into a Block Design Container.<br> 
> **Block Design Container (BDC)** is a new feature in Vivado IP Integrator which allows one or more block designs to be instantiated inside another block design. It allows also DFX flow.
4. Enabled for DFX  of the new **Block Design Container**  (partition).<br>
a. select the sub-block properties and setting the config **ENABLE_DFX** to 1.<br> 
b. validate the block design.<p align="center"><img width="400" height="300"  src="https://github.com/ahmedqamesh/local_workspace/assets/8536649/579bad2f-cefc-4b1e-b16c-2d5259ef78b3"></p>

5. **create reconfigurable module**.<br> 
a. Right  click on the **Block Design Container**.<br> 
b. Select **create reconfigurable module**. <br> 
c. Add another circuit **shift_right**.<br>
* It opens a empty block design with the input and output ports.<br> 
b. Add Here you can add  **shift_right_led** module.<br> 

6. Explore the new **Block Design Container**:<br>
a. A double click on the container opens the options.
b. The option  **Freeze the boundary of this container** should be **unselected** (Selecting this option will lock the boundaries and parameter propagation from the top-level BD will not take place).<br>
c. Two Block designs (**shift_left** and **shift_right**) should be assigned to it (a new BD can be added from block designs that are present in the project can always be added).
* In this example the **shift_left** BD is used as the master instance<p align="center"><img width="750" height="650"  src="https://github.com/ahmedqamesh/local_workspace/assets/8536649/9675056a-bb1c-4fc5-91de-45a831678b7f"></p>

7. Prepare the Design for Implementation <br>
a. In the Flow Navigator, click the **Generate Block Design** command under the IP INTEGRATOR header. <br>
b. In the resulting dialog box, Out of context per IP or Out of context per Block Design, then click Generate (Global will revert to Out of context per Block Design to confirm to DFX rules).<p align="center"><img width="400" height="500"  src="https://github.com/ahmedqamesh/local_workspace/assets/8536649/d28b8ced-754e-4bb4-8b63-64875731f481"></p>

8. Running the Dynamic Function eXchange Wizard.<br>
