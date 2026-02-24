# CEWL
### Command Used
cewl -d 2 -m 4 -w (text file) http://10.0.x.x/

### What This Command Does
This command creates a custom wordlist from the target web server. The "-d 2" lets it follow links 2 levels deep from the page given. The "-m 4" lets it only include words that are 4 or more characters long. The "-w (text file)" makes it write the output to whatever text file you choose. 

# Rsmangler
### Command Used
rsmangler --file (list of possible passwords) --min 9 --max 12 --output (mangled text file)

### What This Command Does 
This command mangles the words in the possible password file I created, changing things such as capitalization, replacing letters with numbers, and adding numbers to the beginning and end of words. The "--min 9" tells it to only generate passwords that are at minimum 9 characters long, and the "--max 12" tells it to not go over 12 characters long. Then the new mangled list is saved to a text file.

# Hydra
### Command Used
hydra -l (username) -P (mangled password file) 10.0.x.x http-get /admin

### What This Command Does
This command uses the mangled password file and the username provided to try to find the password that lets you log in to the given website. "-l (username)" specifies a single username to test, "-P (mangled password file)" sets the file it runs through to find the password, "http-get /admin" tells hydra to use HTTP GET authentication and target the /admin page to brute force login. 

# Issues That Occurred
One big issue I faced during this lab was when I was running the dirb command to try to find the secret domain I was not getting any secret domains. The problem ended up being that i was adding "/bios" to the end of the web address, when it just needed to be http://10.0.x.x/.

# How to Grab Password Hashes
### Commands Used
* tail -n 3 /etc/passwd 
* tail -n 3 /etc/shadow

### What They Do
These commands dump the last three entries in the passwd file and the shadow file. The can be copied out into your own files, such as etc_passwd.txt and etc_shadow.txt which is what I did. 
 
# Shadow File Format
username:$6$rounds=1000$HashedPassword:LastPasswordChange:MiniumumPasswordAge:MaximimumPasswordAge:PasswordWarningPeriod:::

* Username - the username in plaintext
* $6$ - hash type, in this case sha512
* rounds=1000 - sets the hashing rounds to 1000
* $HashedPassword - the password in hash form
* LastPasswordChange - this displays a number that shows how long its been since the password has been changed for that user
* MinimumPasswordAge - this displays a number that shows the minimum number of days required before a user can change their password
* MaximumPasswordAge - this displays the number of days before the password must be changed
* ::: - these are extra fields that have been left blank

# Unshadow
### Command Used
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt

### What It Does
This command combines the passwd and shadow files into one so that JtR can be used against it.

# Cracking with John
### Command Used
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt

### What It Does
This command runs John the Ripper against the hashes in the unshadowed.txt file. It takes one word at a time from rockyou.txt, combines it with the salt from each hash in unshadowed.txt, runs it through sha512 with 1000 rounds, and compares the result to the stored hash. If it matches the password is cracked and is displayed.

# Cracking with Hashcat
### Command Used
hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /usr/share/wordlists/rockyou.txt

### What It Does
This command runs hashcat against the unshadowed hashes using the rockyou wordlist. The -m 1800 tells hashcat the hash type is sha512, -a 0 specifies a straight dictionary attack, -o cracked.txt saves any cracked passwords to an output file, unshadowed.txt is the file containing the hashes to crack, and rockyou.txt is the wordlist it pulls possible passwords from. 

# Link for Hash Code Explanations and Options
https://linuxize.com/post/etc-shadow-file/
