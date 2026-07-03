# Command Explanations

1. `touch original_file.txt`

Explanation: This command created an empty file named original_file.txt. It serves as the original file for demonstrating hard and symbolic links.

2. `echo "Hello Linux" > original_file.txt`

Explanation: This command wrote the text "Hello Linux" into the original file. The content is later used to verify the behavior of the links.

3. `ln original_file.txt hard_link.txt`

Explanation: This command created a hard link named hard_link.txt. Both the original file and the hard link point to the same inode and physical data on the disk.

4. `ln -s original_file.txt sym_link.txt`

Explanation: This command created a symbolic (soft) link named sym_link.txt. It stores only the path to the original file rather than the actual file data.

5. `ls -li original_file.txt hard_link.txt sym_link.txt`

Explanation: This command displayed the inode numbers and file information. I observed that original_file.txt and hard_link.txt shared the same inode number (12063674), while sym_link.txt had a different inode (12063970).

6. `rm original_file.txt`

Explanation: This command deleted the original file. It was used to observe how hard links and symbolic links behave after the original file is removed.

7. `cat hard_link.txt`

Explanation: This command successfully displayed "Hello Linux", confirming that the hard link still points to the file's data even after the original filename was deleted.

8. `cat sym_link.txt`

Explanation: This command returned the error "No such file or directory", showing that the symbolic link became broken because its target file no longer exists.

9. `stat hard_link.txt sym_link.txt`

Explanation: This command displayed detailed metadata such as inode numbers, ownership, permissions, timestamps, file size, and file type for both the hard link and the symbolic link.