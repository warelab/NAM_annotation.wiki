This SOP explains the steps involved after the annotation pipeline. It covers from loading genes to ensemble core database, to improving/refining the models, to running interproScan on proteins, and dumping gff and fasta out of the database 

***

1. Remove the old genes from the core database, load the gene sets directly coming out of Kapeel's annotation pipeline. These genes are the union of mikado and braker annotations. They were further filtered to the following three sets.


    The symlinks in `/sonas-hs/ware/hpc_norepl/data/weix/NAM/` to the data are

   a. this set represents the high confident coding genes: with both 
    1.  AED < 0.75 and 
    2.  phylogenetic conserved at Androgopocea 
   > `UnionFilteredModels -> /sonas-hs/ware/hpc_norepl/data/kapeel/NAM/NAM_Canu1.8_new_runs/mikado_braker.evd.ab.nam.models/aed_lt_75/mikado_braker_pasa_union_all/gff/new/final/aed_lt_75_androp_abv`
        
   b. this set represents maize specific coding genes: 
    1. AED < 0.75 and 
    2. both start and stop codon in the original model 
    > `LineageBothStartStop -> /sonas-hs/ware/hpc_norepl/data/kapeel/NAM/NAM_Canu1.8_new_runs/mikado_braker.evd.ab.nam.models/aed_lt_75/mikado_braker_pasa_union_all/gff/new/final/lineage_specific/lt_75/both-cds-start-stop`
         
   c. this set is maize specific non_coding genes:
    1. AED < 0.75
    2. missing either start codon  or stop codon or both in the original model
    > `LineageNonCoding -> /sonas-hs/ware/hpc_norepl/data/kapeel/NAM/NAM_Canu1.8_new_runs/mikado_braker.evd.ab.nam.models/aed_lt_75/mikado_braker_pasa_union_all/gff/new/final/lineage_specific/lt_75/with-either-cds-start-or-stop-or-both`
        

 * the script is `/sonas-hs/ware/hpc_norepl/data/weix/NAM/scripts/load_all.sh`

   > args1: name line name, for example: cml52

   > args2: the old gene set logic_name to delete, for example, mikado_gene

   > it will create a directory with NAM line name such as cml52/, remove the old gene set under the logic_name "mikado_gene" in the existing ensemble core database, load the 3 sets of genes, coding genes under the name "cshl_gene", non_coding genes under the name  "cshl_noncoding_gene". At each loading, it will ask for the user to confirm the input file is correct, after receiving 'Y' as the answer, it will continue with the loading, after which a check of the translation with protein sequences will be performed. It writes the output in files named translation.*.out.

   > **This is an interactive script, the user needs to confirm the input file is correct by typing 'Y'. Each loading takes about 3 hours**. 

   > **When the script is done running, make sure to check the 3 $nam/badGenes2del.* files, make sure they are all empty, otherwise, it didn't pass the quality check and calls for an investigation.**

* The working directory is `/sonas-hs/ware/hpc_norepl/data/weix/NAM/UnionCore`



 Example with B73:

        cd /sonas-hs/ware/hpc_norepl/data/weix/NAM/UnionCore:
 
        qrsh -V -cwd -l h_vmem=10G,mem_free=5G ../scripts/load_union.sh b73 cshl_gene

                #it will delete from b73 nam core database the old genes under analysis logic_name 'cshl_gene' and load new gene set under the gff file
                #/sonas-hs/ware/hpc_norepl/data/weix/NAM/UnionFilteredModels/b73.mikado.braker.pasa.lt_75.conserved.gff
                #and validate the database with proteins in 
                #/sonas-hs/ware/hpc_norepl/data/weix/NAM/UnionFilteredModels/b73.mikado.braker.pasa.lt_75.conserved.protein.fasta 

                #load maize specific coding genes 
        qrsh -V -cwd -l h_vmem=10G,mem_free=5G  ../scripts/load_union_lineage.sh b73
        
                #load maize specific non_coding genes   
        ../scripts/load_lineage_noncoding.sh b73 
                # load gene as non_coding, there is no translation stored 

                #make a backup before handover for Andrew to fix and polish the models
        mysqldump -u plensembl -pAudreyII -h bhsqldw1 zea_maysb73_core_3_87_1 | gzip > b73/zea_maysb73_core_3_87_1.conservedGenes.bfFix.sql.gz

2. Now hand over the core database to Andrew, he will run his CDS fix pipeline to improve the models. and dump the proteins for interproScan 

3. The really short protein coding genes (with < 50aa) will need to be reassigned to non_coding type, the symlink

        d. transcripts_lt_50aa -> /sonas-hs/ware/hpc_norepl/data/kapeel/NAM/NAM_Canu1.8_new_runs/mikado_braker.evd.ab.nam.models/aed_lt_75/mikado_braker_pasa_union_all/gff/new/final/transcripts_lt_50aa
        #this is also need to be reassigned as nonCoding genes

4. Run interproScan on the proteins


5. Andrew run his TRaCE to assign canonical transcript

6. Dump genes into the following format 
        1) gff with cannonical and interpro domains
        2) fasta files for cDNA, CDs, protein
