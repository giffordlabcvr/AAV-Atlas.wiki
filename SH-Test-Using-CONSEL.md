## **Assessing Phylogenetic Incongruence Using the SH Test (RAxML + CONSEL)**

This section explains how to test for **phylogenetic incongruence** between trees inferred from different partitions of the AAV genome (*cap* and *rep*) using the **Shimodaira-Hasegawa (SH) test**, as implemented in the CONSEL package, available here:

[GitHub](https://github.com/shimo-lab/consel)

[Shimodaira Lab](https://stat.sys.i.kyoto-u.ac.jp/prog/consel/)

It also provides step-by-step instructions for reproducing the analysis.

* * * * *

### **1\. Context and Rationale**

In evolutionary analyses of AAV genomes, incongruence between phylogenies inferred from different genomic regions can indicate **recombination**, **distinct selective pressures**, or **different evolutionary origins**. This analysis compares trees inferred from two functionally distinct genes:

-   The **rep** gene, encoding replication-related proteins.

-   The **cap** gene, encoding the capsid.

To determine whether the topologies inferred from these partitions are **statistically incompatible**, we apply the **Shimodaira-Hasegawa (SH) test**, which evaluates whether observed differences in tree likelihoods are significant under a shared alignment.

* * * * *

### **2\. Workflow Overview**

The SH test requires **per-site log-likelihoods** for each candidate tree, computed on the **same alignment**. Here, we concatenate the high-confidence columns from the *rep* and *cap* partitions into a unified alignment and compute per-site likelihoods for the two competing topologies (the *rep*-based tree and the *cap*-based tree).

* * * * *

### **3\. Step-by-Step Protocol**

#### **Step 1: Prepare Input Files**

-   **Alignment**: Concatenate the final filtered *rep* and *cap* alignments into a single PHYLIP-format file, e.g. `aav-hs-concat.phy`.

    -   Missing regions (e.g., cap columns in the rep alignment) should be represented with `-` gaps.

-   **Trees**: Create a multi-tree Newick file `candidate_trees.tre` with both topologies (one per line).

#### **Step 2: Compute Per-Site Log-Likelihoods Using RAxML**

Use the LG substitution model with gamma rate variation:

```
raxmlHPC -f g -s aav-hs-concat.phy -z candidate_trees.tre -m PROTGAMMALG -n siteLogLi
```

This produces:

-   `RAxML_perSiteLLs.siteLogLi`: per-site log-likelihoods in Tree-Puzzle format.

#### **Step 3: Run CONSEL to Perform SH and AU Tests**

**Convert** the likelihoods to CONSEL's internal format:

```
makermt RAxML_perSiteLLs.siteLogLi
```

Run the test suite:

```
consel RAxML_perSiteLLs
```

Extract p-values:

```
catpv RAxML_perSiteLLs
```

You may also inspect confidence intervals with:

```
catci RAxML_perSiteLLs
```

* * * * *

### **4\. Interpreting Results**

A typical output looks like:


```
# rank item    obs     au     np |     bp     pp     kh     sh    wkh    wsh |
#    1    2 -352.6  0.994  0.992 |  0.991  1.000  0.988  0.988  0.988  0.988 |
#    2    1  352.6  0.006  0.008 |  0.009 7e-154  0.012  0.012  0.012  0.012 |
```

Here:

-   **Tree 2** is strongly supported (AU = 0.994), while

-   **Tree 1** is significantly rejected (AU = 0.006, SH = 0.012).

This indicates **strong phylogenetic incongruence**: the alignment fits one topology **significantly better** than the other.

* * * * *

### **5\. Notes and Recommendations**

-   The SH and AU tests are only valid if **all trees are evaluated on the same alignment**.

-   Using filtered partitions (with low-homology regions removed) improves accuracy.

-   The AU test is considered **more reliable** than SH when comparing >2 trees, but in this two-tree case, they generally agree.

* * * * *

