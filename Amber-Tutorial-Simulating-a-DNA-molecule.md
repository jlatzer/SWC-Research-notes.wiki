This wiki is in regards to the tutorial found at http://ambermd.org/tutorials/basic/tutorial1/index.htm
The overall goal is to simulate a DNA. 

Part I - preparing a DNA file and the two input files for sander using tleap

tleap script
issues Na+ required .... 
tleap -f script_name 

output files 

SIerra Helen and Kevin :) 

2.3) Building the prmtop and inpcrd files

1-Ensure AMBERHOME pathway is set to your amber directory

2-Start xleap using **$AMBERHOME/bin/xleap -s -f $AMBERHOME/dat/leap/cmd/leaprc.DNA.bsc1**
**source leaprc.water.tip3p** command in amber directory

3-This is under the assumption that the file nuc.nab was previously created. In the xleap application, write the following command **dna1 = loadpdb "nuc.pdb"** This will set dna1 as the nuc.pdb file. 

4-To open up the nuc.pdb, simply type **edit dna1** into xleap. A structure will appear.

5-To create the prmtop and inpcrd input files, type **saveamberparm dna1 polyAT_vac.prmtop polyAT_vac.inpcrd** into xleap. Ensure that the files are located in your tutorial folder in your home directory. Use the **mv filename ~/destination** command in your terminal to move necessary files.

6-Next we must create a prmtop file of the neutralized molecule. Add Na+ ions to neutralize the molecule. To do this, simply write** addions dna1 Na+ 0** where addions is the command, molecule is dna1, unit type is Na+ and net charge would be 0. 

7- Save once more using **saveamberparm dna1 polyAT_cio.prmtop polyAT_cio.inpcrd** 

8- create a copy of dna1 and name it dna2 using following command **dna2 = copy dna1**

9- solvate dna1  **solvatebox dna1 TIP3PBOX 8.0**

10- solvate dna2  **solvateoct dna2 TIP3PBOX 8.0**

11- Now save the final set of input files into your tutorial folder by using **saveamberparm dna2 polyAT_wat.prmtop polyAT_wat.inpcrd**


