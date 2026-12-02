# mitochondrial genome 

Assembling the mitochondrial genome, annotating it, and removing it from the nuclear genome. 


## align to reference mitos 

pulled three mitogenomes from NCBI and mapped raw reads to them 

```
#mapping
minimap2 -x map-ont -t 36 /projects/Trussell_Lab/grasshopper/mitogenome/ref_mitogenomes/combined_ref_mitos.fasta /projects/Trussell_Lab/grasshopper/raw_data/Q8_10_28_26_LSK114_ford_grashopper_2.dorado.1.0.0.sup.fastq > grasshopper_ref_mito_minimap2.paf

# pull out just the reads that mapped
less grasshopper_ref_mito_minimap2.paf |awk -F"\t" '($4-$3)>2000 {print $1}' |sort|uniq |seqtk subseq /projects/Trussell_Lab/grasshopper/raw_data/Q8_10_28_26_LSK114_ford_grashopper_2.dorado.1.0.0.sup.fastq - > MitoNanopore2k.fastq

```



