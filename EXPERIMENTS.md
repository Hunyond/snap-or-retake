# Experiment log

It is already at the root of your repository; fill it in as you go.

**What counts as a step.** One change to the data handling, the network, the
training or the prediction, applied on top of the previous step, with the
reason you expected it to help. Another seed, a rerun or the same change twice
is not a step. An ensemble counts once, however many models are in it.

**What counts as an improvement.** The out-of-fold RMSE of the four
`group_strict` folds (the four `*_val.csv` files pooled, `eval_ok` rows) is
lower than the step before. The leaderboard does not count here.

The signature needs at least four steps that improved, in one chain from the
reference to your selected submission. Steps that did not help stay in the
table, marked "no", and the next step builds on the last one that did.

| # | change | why I expected it to help | config | fold 0 | fold 1 | fold 2 | fold 3 | out-of-fold | kept? |
|---|---|---|---|---|---|---|---|---|---|
| 0 | the reference, your own run (about 0.22025) | | `configs/reference.yaml` | | | | | | yes |
| 1 | lr1e-3 | Tried a different config | `configs/lr1e-3.yaml` | 0.1843 | 0.1960 | 0.2316 | 0.1840 | 0.2013| Yes |
| 2 |adds droput| minimal dropout for regularization | `configs/my_try.yaml` | 0.1828 | 0.1875 | 0.2263 | 0.1790 | 0.1963 |Yes |
| 3 | ConvNeXt from scratch (widths 24-192, depths 2-2-4-2, drop path 0.1) | a modern, deeper architecture than SmallCNN | `configs/convnext.yaml` | 0.2194 | 0.2307 | 0.2298 | 0.2067 | 0.2208 | no |
| 4 | pretrained ConvNeXt-Tiny (ImageNet, torchvision, MIT licence), fine-tuned: batch 8, lr 1e-4, 8 epochs, gradient checkpointing | with 1,841 photographs from six independent groups a large network cannot learn good features from scratch (step 3); a pretrained backbone brings them, and fine-tuning only adapts them to usability | `configs/convnext_pretrained.yaml` | 0.1288 | 0.1140 | 0.1251 | 0.1078 | 0.1188 | yes |
| 5 | document-pretrained ResNet-18 (the backbone of microsoft/table-transformer-detection, MIT licence) instead of ConvNeXt-Tiny: batch 16, lr 1e-4, 8 epochs | pretrained on document pages at ~800 px, closer to our photographs than ImageNet | `configs/table_resnet18.yaml` | 0.1459 | 0.1407 | 0.1599 | 0.1348 | 0.1459 | no |
| 6 |Lab_6 resnet18 run | lab 6 requiered it | 'config/resnet18' |0.1296 |0.1317 | 0.1583 |0.1456 |0.1439 |no |

**Selected submission:** step __, `submissions/<file>.csv`, public RMSE ____,
checkpoint `<path or link>`.
