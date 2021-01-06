2. How to check your database configurations.

Start your multiphate Conda environment:  $ conda activate multiphate
Enter your database location(s) in the PhATE Annotation section of your configuration file.
Set appropriate search algorithm(s); example: ncbi_virus_genome_blast=‘true’, blastp=‘true’, phmmer=‘true’
Set appropriate database parameter(s) to ‘true’; example:  phantome_blast=‘true’
Set check_databases=‘true’
Run multiPhATE2:  $ python multiPhate.py myProject.config
multiPhATE2 checks the locations of the NCBI Virus Genome and Phantome databases. 
If all databases are found, you should see the following message: “multiPhate says, User input has been checked. If you are satisfied that your databases are correctly configured, set check_databases to ‘false’ in your configuration file, and proceed with multiPhATE processing. Existing now.”
If an error is detected, you should see a message such as, “multiPhate says, WARNING: Cannot locate sequence database /bogusDir/Databases/Phantome/Phantome_Phage_genes.faa - HMM search will not be done for Phantome. multiPhate says, ERROR: Cannot verify blast database /bogusDir/Databases/Phantome/Phantome_Phage_genes.faa. Please check your configuration file and Databases/ directory.”
