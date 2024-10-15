## JOHN THE RIPPER

To set password for zip file using this command zip --password 1223 file.zip file.txt

To extract the file in hashes using this command zip2john file.zip > zip_hash.txt

To attack the zip file using this command. john --format=zip zip1.hash.txt

Finding the password using this command john -show zip1.hash.txt