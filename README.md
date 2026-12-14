# <a name="documentation"></a>Human enterovirus genome annotation

## [How to annotate EV sequences with VADR](#howto)

## [EV VADR model libraries](#evmodels)

## [Additional VADR documentation](#docs)

## [References](#reference)


---
## <a name="howto"></a>How to annotate EV genomes with VADR

Steps for using VADR for EV annotation:

1. Download and install VADR version 1.8 or later, following the
   instructions on this
   [page](https://github.com/ncbi/vadr/tree/master). Earlier versions
   do not have the `--ncf` option used in step 4. Versions before
   1.7.1, including 1.6.4 and 1.7, also reject the evA model file, do
   not support the serotype classification used by these models, and
   do not have the `--r_file` option.
 
2. Clone the latest EV VADR model library from this repository. <!-- (current release v1.0)<br/>-->
   `git clone git@github.com:greninger-lab/vadr-models-ev.git`<br/>
   <!--or download the current release from [here](https://github.com/greninger-lab/vadr-models-hpiv/releases/tag/v1.0).</br>-->
   Note the path to the directory name created plus the "evA", "evB", "evC", or "evD"
   subdirectory (e.g. /path/to/vadr-models-ev/evA) as `<ev-models-dir-path>`
   for step 4.

3. Remove terminal ambiguous nucleotides from your
   input fasta sequence file using the `fasta-trim-terminal-ambigs.pl`
   script in `$VADRSCRIPTSDIR/miniscripts/`.

   To remove terminal ambiguous nucleotides from your sequence file
   `<input-fasta-file>` and to remove short and long sequences to create a new trimmed file
   `<trimmed-fasta-file>`, execute:

```
$VADRSCRIPTSDIR/miniscripts/fasta-trim-terminal-ambigs.pl --minlen 50 --maxlen 8000 <input-fasta-file> > <trimmed-fasta-file>
```        

4. Run the `v-annotate.pl` program on an input trimmed fasta file with
   EV sequences using the recommended command below. In addition, you
   must indicate the EV species evA, evB, evC or evD as \<ev-key\>.

```
v-annotate.pl -r --r_file <ev-models-dir-path>/<ev-key>.rpn.fa --ncf drop --mkey <ev-key> --mdir <ev-models-dir-path> <fasta-file-to-annotate> <output-directory-to-create>
```

   `--ncf drop` sets the policy for non-coding features (in these models the
   5' and 3' UTRs) that have a fatal alert: the feature is dropped from the
   output instead of the sequence failing. The default is `fail`, under which
   a complete genome whose UTR ends are incomplete or divergent fails on a
   LOW_FEATURE_SIMILARITY_START or LOW_FEATURE_SIMILARITY_END alert in a UTR
   even though its coding regions annotate correctly. This matters most for
   enterovirus B: without `--ncf drop`, 27 of the 62 complete enterovirus B
   genomes in a recent 12-month sample of GenBank fail this way.

   Notes on the results:
   * Each species has its own model library, and VADR does not check
     that a sequence belongs to the species you chose: short sequences
     of another species often pass. Choose \<ev-key\> from your own
     species assignment, for example by BLAST against reference genomes.
   * The serotype (the subgroup in the output) is taken from the most
     similar typed sequence in the model's classification alignment
     (`<ev-key>.stk`), compared over VP1. For a sequence that does not
     cover enough of VP1 (for example a VP4/VP2 or 5' UTR amplicon),
     VADR compares over the region the sequence does cover and reports
     the ALT_REGION_CLASSIFICATION_NN alert. Serotypes reported with
     that alert, especially together with INDEFINITE_CLASSIFICATION_NN,
     are less reliable.

5. After running the `v-annotate.pl` command in step 4, there will be a number of files
   generated in the `<output-directory-to-create>`. Among these files, there are 5-column
   tab-delimited feature table files that end with the suffix `.tbl`. There is a separate
   file for passing (`XXXXX.vadr.pass.tbl`) and failing (`XXXXX.vadr.fail.tbl`) sequences.
   The format of the `.tbl` files is described here:
   https://www.ncbi.nlm.nih.gov/genbank/feature_table/

   More information about understanding failures and error alerts can be found in the VADR
   documentation here: https://github.com/ncbi/vadr/blob/master/documentation/annotate.md

---
## <a name="evmodels"></a>EV VADR model library
* The VADR model libraries for EV annotation are based on multiple sequence alignments and were developed starting with representative RefSeq sequences
  and expanding to include one representative from as many ICTV recognized serotypes as possible. This was done iteratively by manually checking annotation
  and adjusting as necessary. The protein coding region was aligned in protein space and converted to a nucleotide alignment. Structural RNA regions were
  aligned using Infernal's cmsearch and cmalign programs, and combined with the protein coding region and other non-coding regions, largely manually.

* For evA: sequence MH118079.1 was modified by removing the first 8nt (which
  were dissimilar from all other model genomes, and so were considered possibly
  artifactual) and extending the polyA tail from 39 As to 61 As so the model
  length for the polyA tail could match that of evB, evC and evD.

* For evA: the model was changed at the VP1/2A junction so that serotypes
  with extra codons at the VP1 C-terminus (coxsackievirus A6, A4 and A10)
  align correctly, including records that contain only the VP1 gene.
  Previously many such records failed with a frameshift in the
  polyprotein CDS and an unexpected VP1 length. The model now has 42
  additional positions at the end of VP1: model positions up to 3330 are
  unchanged, every model position from 3331 on is shifted by 42 relative
  to the previous evA model, and the model length is 7513 (previously
  7471).

* For evA: for most serotypes (for example coxsackievirus A16, A10 and
  A4, and enterovirus A71), a record that contains only a complete VP1
  gene is annotated with a 3' partial VP1 (for example `1 >891` for the
  VP1 mat_peptide), even though the VP1 gene is complete. This is
  expected and is not an error in the sequence; the VP1 coordinates are
  correct. Complete genomes and other records that extend well into 2A
  are annotated with a complete VP1.

* For evB: five echovirus E3 complete genomes were added to the model's
  alignment so that E3 records that contain only the VP1 gene are
  annotated correctly. Previously some such records failed with a
  frameshift in the polyprotein CDS, and most of the others were
  annotated with a 3' partial VP1 even though the VP1 gene is complete.
  Model coordinates and the model length (7562) are unchanged.

* For evB: two swine vesicular disease virus (SVDV) complete genomes
  were added to the model's alignment with the subgroup `CV-B5-SVDV`, so
  that SVDV records are reported as `CV-B5-SVDV` instead of `CV-B5`.
  SVDV is a variant of coxsackievirus B5, and it is the same enterovirus
  type as CV-B5 under the standard criterion of less than 25% nucleotide
  divergence in VP1 (SVDV VP1 is 78-81% identical to the CV-B5 sequences
  in the alignment). `CV-B5-SVDV` is a convenience label for curators,
  and it is not ICTV controlled vocabulary, unlike every other subgroup
  in these models. It may change in a future release. Model coordinates
  and the model length (7562) are unchanged.

* For evB: for several types (for example coxsackievirus B2 and B5 and
  echovirus E6), a record that contains only a complete VP1 gene, ending
  at the VP1/2A cleavage site with no 2A sequence, is annotated with a
  3' partial VP1 (for example `1 >849` for the VP1 mat_peptide), even
  though the VP1 gene is complete. This is expected and is not an error
  in the sequence; the VP1 coordinates are correct. Complete genomes and
  other records that extend well into 2A are annotated with a complete
  VP1.

---

## <a name="docs"> Additional VADR documentation

* [VADR README](https://github.com/ncbi/vadr/blob/master/README.md#top)
* [VADR installation instructions](https://github.com/ncbi/vadr/blob/master/documentation/install.md#top)
  * [Installation using `vadr-install.sh`](https://github.com/ncbi/vadr/blob/master/documentation/install.md#install)
  * [Setting environment variables](https://github.com/ncbi/vadr/blob/master/documentation/install.md#environment)
  * [Verifying successful installation](https://github.com/ncbi/vadr/blob/master/documentation/install.md#tests)
  * [Further information](https://github.com/ncbi/vadr/blob/master/documentation/install.md#further)
* [`v-build.pl` example usage and command-line options](https://github.com/ncbi/vadr/blob/master/documentation/build.md#top)
  * [`v-build.pl` example usage](https://github.com/ncbi/vadr/blob/master/documentation/build.md#exampleusage)
  * [`v-build.pl` command-line options](https://github.com/ncbi/vadr/blob/master/documentation/build.md#options)
  * [Building a VADR model library](https://github.com/ncbi/vadr/blob/master/documentation/build.md#library)
  * [How the VADR 1.0 model library was constructed](https://github.com/ncbi/vadr/blob/master/documentation/build.md#1.0library)
* [`v-annotate.pl` example usage, command-line options and alert information](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#top)
  * [`v-annotate.pl` example usage](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#exampleusage)
  * [`v-annotate.pl` command-line options](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#options)
  * [Basic Information on `v-annotate.pl` alerts](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#alerts)
  * [Additional information on `v-annotate.pl` alerts](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#alerts2)
* [Explanations and examples of `v-annotate.pl` detailed alert and error messages](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#top)
  * [Output fields with detailed alert and error messages](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#files)
  * [Explanation of sequence and model coordinate fields in `.alt` files](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#coords)
  * [`toy50` toy model used in examples of alert messages](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#toy)
  * [Examples of different alert types and corresponding `.alt` output](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#examples)
  * [Posterior probability annotation in VADR output Stockholm alignments](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#pp)
* [VADR output file formats](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#top)
  * [VADR output files created by all VADR scripts](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#generic)
  * [`v-build.pl` output files](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#build)
  * [`v-annotate.pl` output files](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#annotate)
  * [VADR `coords` coordinate string format](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#coords)
  * [VADR sequence naming conventions](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#seqnames)


## Reference <a name="reference"></a>
* The recommended citation for using VADR is:
  Alejandro A Schäffer, Eneida L Hatcher, Linda Yankie, Lara Shonkwiler,
  J Rodney Brister, Ilene Karsch-Mizrachi, Eric P Nawrocki; *VADR:
  validation and annotation of virus sequence submissions to
  GenBank.* BMC Bioinformatics 21, 211
  (2020). https://doi.org/10.1186/s12859-020-3537-3

* This page was adapted for EV from [Mpox virus annotation](https://github.com/ncbi/vadr/wiki/Mpox-virus-annotation)

---
