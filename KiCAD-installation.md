# KiCAD installation guide
> This will only work for Ubuntu 16.04!

Execute the following commands in the terminal:
```
sudo add-apt-repository --yes ppa:js-reynaud/kicad-4
sudo apt update
sudo apt install kicad
```
Once installed, the generic workflow in KiCAD is:  
1. Create a project.
2. Create a schematic with 'eeschema'.
3. Assign footprints to symbols and generate the netlist.
4. Create a board with 'pcbnew', importing the netlist from 'eeschema'.
5. Test the board using the 'Design Rule Check'.
6. Generate production files.