The root of this repo contains the following:

### test.php 
**A demo** of the contract -- at the stage where it's waiting for the second signature. This runs on a live server and can be viewed (an ran) at: [vileworks.com/contract/test.php](http://vileworks.com/contract/test.php). The only difference between this and contract.php (mentioned below) is that test.php doesn't delete itself when you sign it.

### git-pull.php 
Connects this repository to a live site. PHP code doesn't run on GitHub Pages, so every time a commit is made, GitHub uses a web hook to trigger a "git pull" command on the live server.

### /generator/ 
The Contract Generator. It can be used at [vileworks.com/contract/generator/](http://vileworks.com/contract/generator/).

### index.html 
Redirects to GitHub project page.

### [contract.php ](https://github.com/nonsalant/contract/blob/master/contract.php)
**All code (PHP, CSS, HTML, PNG-data, JS) required by a stand-alone contract file**. The Generator mentioned above generates a file like this, but with custom HTML for the contract copy, a real signature, and name like 1447311912.php.

### .htaccess 
Blocks access to contract.php on the live server. Because this file deletes itself once signed and we need it in the repo.

### readme.md
Read me file.