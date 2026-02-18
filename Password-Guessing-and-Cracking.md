Notes on using CEWL
Notes on using rsmanglier with parameters
Make note of any issues and how they were resolved
Notes on medusa, hydra, ncrack - whatever you used

# How to Use CEWL
### Command Used
cewl -d 2 -m 4 -w (text file) http://10.0.x.x/

### What This Command Does
This command creates a custom wordlist from the target web server. The "-d 2" lets it follow links 2 levels deep from the page given. The "-m 4" lets it only include words that are 4 or more characters long. The "-w (text file)" makes it write the output to whatever text file you choose. 
