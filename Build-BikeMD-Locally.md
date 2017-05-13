# Get a local version of BikeMD Running on your machine...
1. clone the repo:


`git clone https://github.com/bike-md/bike_md.git`


2. Create a virtualenv, I prefer this because it eliminates a lot of package install issues:


`echo layout python3 > .envrc`


4. Install packages:


`pip install -r requirements.txt`


5. Set up postgreSQL if you don't have it already. Install guide [here](http://postgresguide.com/)


   a. Set up a database called BIKEMD, I recommend using Potico to manage postgreSQL DBs.

6. Configure your settings_example.py file if needed:


   a. Remove the word 'example', making the new title settings.py. This will be your local settings file and will be ignored when you push.
   *Note: IF you used the DB name recommended above there shouldn't be anything to configure.*

7. Run migrations:


`python manage.py migrate`


8. Create super user and tech. For now run the following command 1st.

`python manage.py createsuperuser`

And then create a tech manually using a DB tool. The tech creation method is on the list
of things to do.


9. Thats it! you can now run a fully functional local copy of the site:


`python manage.py runserver`

