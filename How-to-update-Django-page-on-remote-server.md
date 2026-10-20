# How to update Django page on remote server using Apache2 service


1. Open a terminal and SSH onto the remote server; `ssh <username>@<ip-address>`.
   For the server running annotationweb-lung, use your SINTEF username and password.

> [!NOTE]
> Some of the following commands may require `sudo` (superuser) permissions. Use `sudo` before the command, or use `sudo su` + your password to activate "persistent" sudo mode.

### Update code repository with changes

2. Navigate to the folder holding the Django repository
   `cd /var/www/annotationweb_lung`
3. Stash the `settings.py` file to avoid merging conflicts and so it doesn't get overwritten
   `git stash -m "Stash settings" -- annotationweb/settings.py`
4. Pull the latest changes from GitHub on the relevant branch
   `git pull`
5. Unstash `annotationweb/settings.py` again using `git stash pop`

> [!NOTE]
> If you have to use sudo, you might need to call `sudo -E git pull` to pass the current user's environment to the sudo commend

> [!TIP]
> If the git remotes are defined as SSH (check this with `git remote -v`),  you must have an SSH key on the server that is uploaded to GitHub to allow read/write from the remote repo. See
[how to generate a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and
[how to add an SSH key to GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) for instructions. Then, try the `git pull`command again.

### Update django server

6. Activate the virtual environment
   `source environment/bin/activate`
7. Run the necessary django commands:
	- `python manage.py makemigrations` --> This will make migrations for any un-migrated database changes. Ideally, new migrations have been pushed with the code updates, but if not, make sure to push any new migrations to the remote GitHub repo so others can work from the same database migrations.
	- `python manage.py migrate` --> Applies any new migrations to the database
	- `python manage.py collectstatic` --> Collects any new/updated static files (e.g. `.js`, `.css`) in the dedicated `static/` folder.

> [!NOTE]
> Depending on the file permissions, you might need superuser/root access to perform the above commands. If you get an error: Activate sudo mode using `sudo su`, reactivate the virtual environment, and try again.

### Restart the Apache2 server

8. Run `sudo systemctl restart apache2`
9. Check that the apache2 server is running with (possibly `sudo`first) `systemctl status apache2`

### Check the web interface

10. Go to `lungdata-medtech.sintef.no` and verify that the web server is running (the page loads) and also the changes if possible
