For this project, we initially hosted our webpage on GitHub Pages and then later used Digital Ocean. This section will describe both of these processes, starting with setting up GitHub Pages.

## GitHub Pages

This section will describe how we setup our webpage using GitHub Pages. You can signup for a free account on GitHub, which gives you access to public repositories and allows you to host on GitHub Pages, or you can get an educational account if you are a student to get access to private repositories.

You will need to signup for an account on Namecheap to acquire a URL for the webpage. Using a student email to signup will allow use of the .me domain for free.

After acquiring the domain name of choice, create a new text file on the GitHub repository containing the domain name. Save the file as CNAME and commit it to the repository.

Next you go to the dashboard of your Namecheap account and click on the domain list tab to show a list of your domain names. Click on the "Manage" button for the desired name and select the "Advanced DNS" option. You'll need to add/adjust the records as follows:

      Type: A Record; Host: @; Value/IP Address: 192.30.252.153; TTL: Automatic.
      Type: A Record; Host: @; Value/IP Address: 192.30.252.154; TTL: Automatic.
      Type: CNAME Record; Host: www; Value/IP Address: username.github.io; TTL: Automatic.

The page should now be setup, though it may take about 30 minutes to an hour until the URL will redirect to the GitHub Pages webpage.

## Digital Ocean

For the final phase of this project, we setup the hosting for our website using Digital Ocean. You can create an account on Digital Ocean for free, though you will have to enter payment information upon signing up. Next go to education.github.com/pack/offers. You should have signed up for a student developer pack. Scroll down to find the section for digital ocean and claim a promo code. Login to your Digital Ocean account and at the bottom select the "Have a Promo Code?" option and enter in the code you received from the GitHub student developer pack.

After completing the above steps, select "Create a New Droplet" with the following options:

Droplet Options -
Choose an image: Ubuntu 16.04.2 x64 (should be selected by default)
Choose a size: $5/mo (just choose the smallest, it should be fine)
Add block storage: (skip)
Choose a datacenter region: New York (should be selected by default)
Select additional options: (skip)
Add your SSH keys: (skip)
Finalize and Create: 1 Droplet, Enter whatever name you want

Once all of this is entered, click "Create". You should receive an email listing your Droplet Name, IP Address, Username and Default Password.

Use SSH to login to your Droplet on Digital Ocean:
you will be prompted to change your password

      ssh root@<your_ip_address>

Update and install apache:

      sudo apt-get update
      sudo apt-get install apache2

Install Web Server Gateway Interface(WSGI):

      sudo apt-get install libapache2-mod-wsgi python-dev

Enable mod_wsgi with:

      sudo a2enmod wsgi

Create a Flask Application:

Move to the /var/www/ directory:

      cd /var/www/
Clone your project from GitHub:

      git clone https://github.com/yourgithub/cs329e-idb.git
Move into your project directory:

      cd cs329e-idb

Set up a virtual environment:

      sudo apt-get install python-pip
      sudo pip install virtualenv
      sudo virtualenv –p python3 venv

You will now want to install Flask or install the needed python packages from requirements.txt:
   
      pip install Flask

or

      pip install -r requirements.txt