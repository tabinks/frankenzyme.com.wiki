Map the Exome Annotations to the Gene Names
===========================================
* Download gene2refseq.gz  This has the NM_, NP_ and gene name information
```
ftp://ftp.ncbi.nih.gov/gene/DATA/gene2refseq.gz
```
* Convert the protein.fa file to a single line format
```
awk '/^>/ {printf("\n%s\n",$0);next; } { printf("%s",$0);}  END {printf("\n");}' < protein.fa > protein_single.fa

# Put them on the same line (separate python file)
infile = open('/Users/tbinkowski/protein_single.fa')
for line in infile:
    if line.startswith('>'):
        print "%s | %s" % (line.rstrip('\n'),next(infile).rstrip('\n'))
infile.close()
```