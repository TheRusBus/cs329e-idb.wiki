For this project, we initially hosted our webpage on GitHub Pages and then later used Digital Ocean. This section will describe both of these processes, starting with setting up GitHub Pages.

## GitHub Pages

This section will describe how we setup our webpage using GitHub Pages. You can signup for a free account on GitHub, which gives you access to public repositories and allows you to host on GitHub Pages, or you can get an educational account if you are a student to get access to private repositories.

You will need to signup for an account on Namecheap to acquire a URL for the webpage. Using a student email to signup will allow use of the .me domain for free.

After acquiring the domain name of choice, create a new text file on the GitHub repository containing the domain name. Save the file as CNAME and commit it to the repository.

Next you go to the dashboard of your Namecheap account and click on the domain list tab to show a list of your domain names. Click on the "Manage" button for the desired name and select the "Advanced DNS" option. You'll need to add/adjust the records as follows:

+     Type: A Record; Host: @; Value/IP Address: 192.30.252.153; TTL: Automatic.
+     Type: A Record; Host: @; Value/IP Address: 192.30.252.154; TTL: Automatic.
+     Type: CNAME Record; Host: www; Value/IP Address: username.github.io; TTL: Automatic.

The page should now be setup, though it may take about 30 minutes to an hour until the URL will redirect to the GitHub Pages webpage.

## Digital Ocean

For the final phase of this project, we setup the hosting for our website using Digital Ocean.