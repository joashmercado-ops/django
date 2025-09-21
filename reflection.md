Reflection

Working on this Django setup came with a number of difficulties that I had to overcome step by step. The first problem was that the manage.py file was missing, which signaled that the project had not been initialized in the correct folder. To resolve this, I re-created the Django project inside the MySite directory, making sure the file structure was properly aligned with Django’s requirements.

Another issue arose when I encountered the TemplateDoesNotExist error while trying to load home.html. The cause was that my template files were not stored in the right location, so Django could not find them. I fixed this by creating a templates folder within my app and moving base.html, home.html, and about.html there.

The last challenge came when pushing my code to GitHub. Since no remote repository had been configured, Git rejected the push. I solved this by creating a repository on GitHub, linking it to my project as the remote, and then committing and pushing successfully.

Overall, this process improved my understanding of Django’s structure, template inheritance, and Git workflows, while also giving me valuable troubleshooting experience.