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
