Map the Exome Annotations to the Gene Names
===========================================
* Download gene2refseq.gz  This has the NM_, NP_ and gene name information
```bash
wget ftp://ftp.ncbi.nih.gov/gene/DATA/gene2refseq.gz
```
* Convert the protein.fa (NCBI download) file to a single line format and then put them on the same line (separate python file)
```bash
awk '/^>/ {printf("\n%s\n",$0);next; } { printf("%s",$0);}  END {printf("\n");}' < protein.fa > protein_single.fa

infile = open('/Users/tbinkowski/protein_single.fa')
for line in infile:
    if line.startswith('>'):
        print "%s | %s" % (line.rstrip('\n'),next(infile).rstrip('\n'))
infile.close()
```

* Run `createProteinLookup.py` script.  This does the following:
 - Creates lookup table for protein sequence
 - Map refseq (NP to NM)
 - Creates an annotated table for chip SNP annotations from Illumina (12v1-2 annotations).  Note that you need to remove the summary lines at the end of the file
 
```bash
python createProteinLookup.py >| snpAnnotation.txt
```



Analysis of Delta Peptides
=============================
* Find delta SNP and create peptides.  Will output peptide-#.txt and deltaSNPs-#.txt files.
```bash
python find diff [1-12]
for i in {1..12}; do echo "python findDiff.py $i & ";done | sh
```

* Concatenate all the delta SNPs for the entire 11 PD cohort.
```bash 
cat deltaSNPs-*.txt | sort | uniq -c > deltaSNPs-allUnique.txt
```

* Concatenate all the delta SNPs for GvHD positive.  Which ones are in all?
```bash
cat deltaSNPs-5.txt deltaSNPs-8.txt deltaSNPs-9.txt deltaSNPs-10.txt deltaSNPs-11.txt | sort | uniq -c | sort -n
awk '{if ($1=="5") {print $0}}' deltaSNPs-gvhd.txt  > deltaSNPs-presentInAllGVHD.txt
```

* Get the distribution of AA substitutions across all delta SNPs
```
grep Missense unique.txt | awk '{print $8}' | awk -F"_" '{print $2}' | awk '{print substr($1,0,1),substr($1,length,1)}' |sort | uniq -c | sort -n
```



Scripts and Commands
=====================
```
grep Missense deltaSNPs-presentInAllGVHD.txt | awk '{print $10}' | sort -u | python quickAnnotate.py
```