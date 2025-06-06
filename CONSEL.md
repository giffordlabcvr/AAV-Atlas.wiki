## Running CONSEL

First obtain the program:

[On GitHub](https://github.com/shimo-lab/consel)



### 💡 **Practical Steps for Running SH Test in CONSEL:**

1.  **Generate site-wise log-likelihoods** from your phylogenetic trees:

    -   If using **RAxML**:

```
raxmlHPC-PTHREADS -f G -m GTRGAMMA -s alignment.fasta -t best_tree.tre -z alternative_trees.tre -n SH_test_output
```

> The `-f G` option computes site-wise log-likelihoods for the provided trees.

2.  **Prepare input for CONSEL**:

    -   Convert **RAxML** output to CONSEL-compatible format using **`makermt`**:

```
makermt --puzzle SH_test_output
```

3.  **Run CONSEL**:

Estimate p-values:

```
consel SH_test_output
```

Summarise results

```
catpv SH_test_output
```