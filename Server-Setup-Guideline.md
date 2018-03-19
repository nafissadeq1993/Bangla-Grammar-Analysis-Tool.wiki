# Install Git
Install the latest version of git from [Git Download Site](https://git-scm.com/downloads)

# Get Server project from bitbucket, enter credentials
`git clone https://nafissadeq1993@bitbucket.org/nafissadeq1993/mygrammarrepository.git
`
# Install python
For windows, download and install python 3.5 from [Python Website](https://www.python.org/downloads/release/python-352/ )
For Ubuntu, python should be installed by default.

# Install Pip
For windows, pip should be automatically installed during python installation
For ubuntu, use command
`sudo apt-get install python3-pip`

# Add Environment Variables (windows only)
For windows, add python and pip to environment variable, for example I had to add
`C:\Users\HP\AppData\Local\Programs\Python\Python35\`
and
`C:\Users\HP\AppData\Local\Programs\Python\Python35\Scripts\` for python and pip respectively.

# Install Django 
 `pip3 install django==1.11.7`

# Install Django REST framework
 `pip3 install djangorestframework`

# Install Django Cors Headers
` pip3 install django-cors-headers`

# Install windows unicode console
`pip3 install win-unicode-console`

# Install postman
Install postman for testing rest API from [Postman Website](https://www.getpostman.com/apps)

# Add serverIP to allowed hosts
Add server IP to the list of allowed hosts in settings.py ("\GrammarApp\restBackend\settings.py")

# Run server
Go inside the "GrammarApp" directory and run
`python3 manage.py runserver serverIP:serverPort`


