This wiki is in regards to the tutorial found at http://ambermd.org/tutorials/basic/tutorial1/index.htm
The overall goal is to simulate a DNA. 

Part I - preparing a DNA file and the two input files for sander using tleap

tleap script
issues Na+ required .... 
tleap -f script_name 

output files 

SIerra Helen and Kevin :) 



# _2.3) Building the prmtop and inpcrd files_

1-Ensure AMBERHOME pathway is set to your amber directory

2-Start xleap using **$AMBERHOME/bin/xleap -s -f $AMBERHOME/dat/leap/cmd/leaprc.DNA.bsc1**
**source leaprc.water.tip3p** command in amber directory

3-This is under the assumption that the file nuc.nab was previously created. In the xleap application, write the following command **dna1 = loadpdb "nuc.pdb"** This will set dna1 as the nuc.pdb file. 

4-To open up the nuc.pdb, simply type **edit dna1** into xleap. A structure will appear.

5-To create the prmtop and inpcrd input files, type **saveamberparm dna1 polyAT_vac.prmtop polyAT_vac.inpcrd** into xleap. Ensure that the files are located in your tutorial folder in your home directory. Use the **mv filename ~/destination** command in your terminal to move necessary files.

6-Next we must create a prmtop file of the neutralized molecule. Add Na+ ions to neutralize the molecule. To do this, simply write **addions dna1 Na+ 0** where addions is the command, molecule is dna1, unit type is Na+ and net charge would be 0. 

7- Save once more using **saveamberparm dna1 polyAT_cio.prmtop polyAT_cio.inpcrd** 

8- create a copy of dna1 and name it dna2 using following command **dna2 = copy dna1**

9- solvate dna1  **solvatebox dna1 TIP3PBOX 8.0**

10- solvate dna2  **solvateoct dna2 TIP3PBOX 8.0**

11- Now save the final set of input files into your tutorial folder by using **saveamberparm dna2 polyAT_wat.prmtop polyAT_wat.inpcrd**



## _Section 3: Running Minimization and Molecular Dynamics (in vacuo)_

1- Create mdin file using editor and place in tutorial folder and name  _polyAT_vac_init_min.in_. The following should be saved in the file:


`polyA-polyT 10-mer: initial minimization prior to MD**`

 `**&cntrl**`
 
 `**imin   = 1,**`
 
 `**maxcyc = 500,**`
 
 `**ncyc   = 250,**`
 
 `**ntb    = 0,**`
 
 `**igb    = 0,**`
 
 `**cut    = 12**`
 
`**/`

2- Now run sander using the following command and input files

 `$AMBERHOME/bin/sander -O -i polyAT_vac_init_min.in -o polyAT_vac_init_min.out -c polyAT_vac.inpcrd -p polyAT_vac.prmtop -r polyAT_vac_init_min.rst`


### _3.2) Running MD in-vacuo_

1- Create two files using editor and save in your tutorial folder: 

**polyAT_vac_md1_12Acut.in**

`10-mer DNA MD in-vacuo, 12 angstrom cut off`

 `&cntrl`

  `imin = 0, ntb = 0,`

  `igb = 0, ntpr = 100, ntwx = 100,`

  `ntt = 3, gamma_ln = 1.0,`

  `tempi = 300.0, temp0 = 300.0`

  `nstlim = 100000, dt = 0.001,`

  `cut = 12.0`

 `/`
 

**polyAT_vac_md1_nocut.in**

`10-mer DNA MD in-vacuo, infinite cut off`

 `&cntrl`

  `imin = 0, ntb = 0,`

  `igb = 0, ntpr = 100, ntwx = 100,`

  `ntt = 3, gamma_ln = 1.0,`

  `tempi = 300.0, temp0 = 300.0`

  `nstlim = 100000, dt = 0.001,`

  `cut = 999`

 `/`
 
2- Run the two files using these two commands

**12 angstrom cut off**

`$AMBERHOME/bin/sander -O -i polyAT_vac_md1_12Acut.in -o polyAT_vac_md1_12Acut.out -c polyAT_vac_init_min.rst -p polyAT_vac.prmtop -r polyAT_vac_md1_12Acut.rst -x polyAT_vac_md1_12Acut.mdcrd`

**uncut**

`$AMBERHOME/bin/sander -O -i polyAT_vac_md1_nocut.in -o polyAT_vac_md1_nocut.out -c polyAT_vac_init_min.rst -p polyAT_vac.prmtop -r polyAT_vac_md1_nocut.rst -x polyAT_vac_md1_nocut.mdcrd`

To see progress of the simulations, `use tail -f polyAT_vac_md1_12Acut.out` in terminal.

