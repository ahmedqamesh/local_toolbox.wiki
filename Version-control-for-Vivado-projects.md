
1. Determine the folder/file structure that you want to use for the version controlled files.

![Screenshot from 2023-07-27 16-33-04](https://github.com/ahmedqamesh/local_workspace/assets/8536649/96cfb77f-b72b-4d6e-8e1e-225cf26cc9a2)

2. Assuming you’ve created a project using the GUI - from the File menu, select **Write Project Tcl**.
3. Choose a name and location for the output Tcl script file (e.g ‘build.tcl’) and locate it in the project folder (vivado).<br/>
**Note**: deselect all the options. <br/>

![Screenshot from 2023-07-27 16-36-47](https://github.com/ahmedqamesh/local_workspace/assets/8536649/66c42792-4ceb-44d1-b510-f4b24d8720bc)

4. Modify the build script!
a.  replace these lines:
'''

# Set the reference directory for source file relative paths
set origin_dir "."
# Set the directory path for the original project from where this script was exported`
set orig_proj_dir "[file normalize "$origin_dir/orig-project"]"
# Create project
create_project myproject ./myproject`
'''


With these:

# Set the reference directory to where the script is
set origin_dir [file dirname [info script]]

# Create project
create_project myproject $origin_dir/myproject