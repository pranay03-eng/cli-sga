# Summary of Findings

The experiment demonstrated the difference between hard links and symbolic links in Linux. The original file and hard link shared the same inode number (1310801), proving that they reference the same file. The symbolic link had a different inode number because it stores only the pathname of the original file.

After deleting `original.txt`, the hard link remained functional and continued to provide access to the file contents. However, the symbolic link became broken because its target file no longer existed. This experiment highlights that hard links provide greater reliability for file access, while symbolic links offer more flexibility by linking across file systems.