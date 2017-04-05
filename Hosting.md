This page will describe how we setup our webpage using Github Pages. You can signup for a free account on Github, which gives you access to public repositories and allows you to host on Github Pages, or you can get an educational account if you are a student to get access to private repositories.

You will need to signup for an account on Namecheap to acquire a URL for the webpage. Using a student email to signup will allow use of the .me domain for free.

After acquiring the domain name of choice, create a new text file on the Github repository containing the domain name. Save the file as CNAME and commit it to the repository.

Next you go to the dashboard of your Namecheap account and click on the domain list tab to show a list of your domain names. Click on the "Manage" button for the desired name and select the "Advanced DNS" option. You'll need to add/adjust the records as follows:

+     Type: A Record; Host: @; Value/IP Address: 192.30.252.153; TTL: Automatic.
+     Type: A Record; Host: @; Value/IP Address: 192.30.252.154; TTL: Automatic.
+     Type: CNAME Record; Host: www; Value/IP Address: username.github.io; TTL: Automatic.

The page should now be setup, though it may take about 30 minutes to an hour until the URL will redirect to the Github Pages webpage.

For the final phase of this project, we plan on setting up our website using Digital Ocean.