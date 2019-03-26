# Setup
Only one user at a time should be able to control a partition or create and edit partitions. To achieve this, the user right management from the django framework is used.

To use the interface every user needs an account. User creation is done through the standard django admin page. To use this one first needs to create a superuser by using the following command in the project folder:
``python3 Django/ECS_GUI/manage.py createsuperuser``
and follow the prompted instructions.

**Do not use the superuser as a regular user!(only to create and edit users)**

To create user access the admin page by using the following link: ``https://<serveraddress:port>/admin/``.

Click on adduser, type in a name and password and click on continue editing. At user Permissions add
* GUI | pcamodel | can take control: to allow the user to take control of partitions
* GUI | ecsmodel | can take control: to allow the user to take control of the ecs

# General Layout

