# Work Flow
Your local repository consists of three "trees" maintained by git. The first is your working directory, which holds the actual file; the second is the index, which acts like a cache area, temporarily saving your changes; the last is HEAD, which points to the result of your last commit.

# Object
Let's talk about the tree object first. Git stores content in a simpler way than a UNIX file system. All content is stored as a tree or blob object, where the tree object corresponds to the UNIX directory and the blob object corresponds to the inodes or file content. A single tree object contains one or more tree records, each containing a SHA-1 pointer to a blob or child tree object with the permission mode, type, and file name information for that object.
Let's talk about the commit object again, using the commit-tree command. Each commit object points to a snapshot of the tree object you created.

save blob --> update index --> create tree object --> create commit object 
