# MLNotebooks - 01-JUL-2026
Please follow following instructions to upload into github
Installed Git-2.54.0-64-bit in my Lenovo Desktop
Using git command on windows powershell
--------------------------------------------
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks>  git config --global user.email ghdinesh@gmail.com
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks>  git config --global user.name Dineshchandra

PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks> git init
Reinitialized existing Git repository in C:/Users/Dineshchandra GH/Downloads/MLNotebooks/.git/
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks> git add .
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks> git add .
warning: in the working copy of 'CNN_RNN_Selection.ipynb', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'CNN_model_summary.ipynb', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'Model_selection_CNN_or_RNN.ipynb', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'Model_selection_CNN_timeseries.ipynb', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'Training_and_Validation_Loss_.ipynb', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'Volatality_Clustering_GRU_labels.ipynb', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'Volatality_Clustering_RNN.ipynb', LF will be replaced by CRLF the next time Git touches it
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks> git commit -m "Initial commit"
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks> git commit -m "Initial commit"
[main (root-commit) 5a0e091] Initial commit
 8 files changed, 3296 insertions(+)
 create mode 100644 CNN_RNN_Selection.ipynb
 create mode 100644 CNN_model_summary.ipynb
 create mode 100644 Model_selection_CNN_or_RNN.ipynb
 create mode 100644 Model_selection_CNN_timeseries.ipynb
 create mode 100644 README.md
 create mode 100644 Training_and_Validation_Loss_.ipynb
 create mode 100644 Volatality_Clustering_GRU_labels.ipynb
 create mode 100644 Volatality_Clustering_RNN.ipynb
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks> git branch -M main
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks> git push -u origin main
Enumerating objects: 10, done.
Counting objects: 100% (10/10), done.
Delta compression using up to 12 threads
Compressing objects: 100% (9/9), done.
Writing objects: 100% (10/10), 908.39 KiB | 15.14 MiB/s, done.
Total 10 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/ghdinesh/MLNotebooks.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks>

----------------------------------------------------
git Pull instructions:
------------------------------------------------------
git add --renormalize .
git commit -m "Normalize line endings"
git push

PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks> git pull
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 1.93 KiB | 141.00 KiB/s, done.
From https://github.com/ghdinesh/MLNotebooks
   5a0e091..4d2ae9e  main       -> origin/main
Updating 5a0e091..4d2ae9e
Fast-forward
 README.md | Bin 32 -> 2859 bytes
 1 file changed, 0 insertions(+), 0 deletions(-)
PS C:\Users\Dineshchandra GH\Downloads\MLNotebooks>
