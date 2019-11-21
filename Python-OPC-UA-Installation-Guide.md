# *What is OPCUA*
*OPC UA* (short for O pen P latform C ommunications U nited A rchitecture) is a standard that defines the communication of data between devices (machine-to-machine or computer-to-machine communication) from different manufactures. Transmitted data may be digital or analog. 
Communication Is happening as follow:
## The devices are connected to Computer via proper industrial communication mode [eg profibus, industrial Ethernet, HART, etc].
## The data is accessed through a scada or dcs and  here comes the role of OPC server.
## The OPC server can communicate with one or more OPC clients.
<p align="center">
  <img src="https://github.com/ahmedqamesh/MyWorkSpace/blob/master/images/opc_server30.jpg" width="500" title="">
</p>
# *Documentation*
Python OPC UA CANopen server for DCS Controller can be found at "DCSController":https://opcuacanopenfordcscontroller.readthedocs.io/en/latest/installation.html
To clone the OPCUAproject in your directory:
<pre><code>git clone git@git.uni-wuppertal.de:ATLAS_DCS/OPCUA.git </code></pre>
# *Installing Dependencies*
<pre><code>pip install coloredlogs verboselogs aenum cryptography
conda install -c bioconda aenum
conda install -c bioconda/label/cf201901 aenum</code></pre>
# *Install OPCUA package*
With pip (the package was ealier called freeopcua):
<pre><code>pip install opcua # Library </code></pre>For *Ubuntu*:<pre><code>sudo apt install python-opcua # Library 
sudo apt install python-opcua-tools # Command-line tools </code></pre>
# *Canlib package*
CANlib is used to interact with Kvaser CAN devices connected to your computer and the CAN bus. The package can find out where CANlib SDK is installed in order to find the .dll files. If that fails, or you just want to tell the module where the needed .dll are placed, set the environment variable `KVDLLPATH’ to point to the directory in question.
Under the project OPCUA
pip install canlib-1.6.615-py2.py3-none-any.whl
Or ./canlib-1.6.615-py2.py3-none-any.whl
Installing Anagate
The AnaGate CAN Gateway basically works as a CAN master with no own CAN identifier on the bus. For this reason the AnaGate CAN X4 provides an ethernet interface and four independent electrically isolated CAN interface.
Under the project OPCUA
pip install anagate-0.1.0-py3-none-any.whl
Check that everything is fine
Connect your  AnaGate CAN Gateway 
The device must be supplied via the power plug with a recommended tension from 9 to 24 V.
Insert the included LAN cable into the plug labelled LAN and connect it either to a hub or switch. 
Open a terminal 
ping 192.168.1.254
https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-10-cosmic-cuttlefish-linux
===============================================
Installing OPCUA package
Make sure that your Python installation also contains pip. In the top level directory of this repository (where the file setup.py lies) use it to install the package.
pip install .
If you want to modify the code then use
pip install -e .





