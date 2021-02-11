## Git push fails

![refspec error](https://github.com/labordynamicsinstitute/replicability-training/blob/f02ebfa984b8960aa814c02d952baeacecadbe54/images/git-refspec-image.png)
- Solution: You failed to add a commit message. You should try the commit again, or [amend the commit](https://help.github.com/articles/changing-a-commit-message/).


## Git commit or add fails

1. There's a bug with Git on Shared filesystems. While you can run software on the shared drive across all CISER nodes, including this instance (i.e., the U: drive), any Git action will fail using the command line tools.

![git commit error](https://github.com/labordynamicsinstitute/replicability-training/blob/f02ebfa984b8960aa814c02d952baeacecadbe54/images/git-commit-image.png)

2. As a workaround, you can do one of two things:
  - on the instance, go into "This PC" -> "C" -> "Users" -> (NetID) -> "Documents" and clone the repository there. However, BEWARE that this will be wiped if you delete the instance! Be sure to commit everything again before leaving.
  - on the instance, copy the existing git clone (the entire directory) to "This PC" -> "C" -> "Users" -> (NetID) -> "Documents". Then git add/commit/push from there.