Hosting/serving the app is where things can become a bit tricky for users new to python.  It is hard to provide a detailed tutorial, as hosting is out of the scope of this project.  However, here are a few resources that can help get you started!  If you still need help, feel free to visit our discord!  As long as you're willing to put in the work, there are those willing to help!

https://discord.gg/wrjuSaZCFh

### Cloud Hosting

Essentially, you are just looking to have the app run on a computer (virtual machine) that will be up 24/7.  There are a few other things like networking and security that cloud hosts handle.  However, at the end of the day, it will be like running the app on your computer/PC.

The most common hosts like AWS, Linode, Heroku, DigitalOcean, etc. I have personally found DigitalOcean to be the best. Using the referral link below, you can get up to $200 in credits for 60 days.

[https://m.do.co/c/2865cad8f863](https://m.do.co/c/2865cad8f863)

<a href="https://www.digitalocean.com/?refcode=2865cad8f863&utm_campaign=Referral_Invite&utm_medium=Referral_Program&utm_source=badge"><img src="https://web-platforms.sfo2.digitaloceanspaces.com/WWW/Badge%203.svg" alt="DigitalOcean Referral Badge" /></a>

Here are some links to help you get started:

* [Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04#step-5-running-a-docker-container)
* [Deploying flask project](https://flask.palletsprojects.com/en/2.2.x/deploying/)


### Using a personal PC?
You _can_ use your personal PC and it isn't the worst idea in the world for a project of this size.  However, I would _highly_ recommend using a free service called [Ngrok](https://ngrok.com/).  This will allow you to tunnel traffic from your computer to the internet.  Otherwise, you would have to open ports which can be a headache and a security risk.

Below is a general idea of what one would need to do.

* Set up Ngrok ([Getting started with Ngrok](https://ngrok.com/docs/getting-started))
* Use the command `python3 tvwb.py start` (or with docker `docker-compose run app start`) to start the TVWB service.
* Tunnel port 5000 (`ngrok http 5000`)
* Send your webhooks to the Ngrok URL (keep in mind the /webhook endpoint)

Sorry for the lack of details regarding this part.  The scope of hosting can be dependent on too many things to count.  However, I would gladly accept any recommendations/documentation to expand on this part!
