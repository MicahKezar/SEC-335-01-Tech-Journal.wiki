# Password Cracking Notes

## Finding the credentials to crack
In this weeks lab, we looked in the /etc/passwd and /etc/shadow directories and grabbed the last 3 entries. 

Next, we used the unshadow utility to combine the information found in both /etc/passwd and /etc/shadow to create our "unshadowed" txt file that John The Ripper can use. 

## Using John The Ripper
Next, we used john the ripper against our unshadow.txt to crack the passwords using this command: `john --wordlist=small.txt unshadow.txt`

## Using Hashcat
Because Hashcat is arguably better than John The Ripper, we also used Hashcat to do crack these encrypted passwords. The command we used was `hashcat -m 1800 -a 0 -o cracked.txt unshadow.txt rockyou.txt`
This command will create a new .txt called cracked that will contain all the information. It uses the unshadow.txt file as the file it has to crack, and it uses rockyou.txt as the dictionary. 