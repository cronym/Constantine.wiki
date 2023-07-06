## How do I set up the scheduled deleter?

### GitHub first steps

First, you'll need your own GitHub account if you don't have one already. Hit that "Sign up" button in the top right and then come back.

Fork the repository by clicking this button

<img width="1201" alt="Screenshot 2023-07-05 at 3 49 30 PM" src="https://github.com/cronym/Constantine/assets/858628/2153a04f-6a97-49dc-adf6-7059a58beac0">

Forking creates a copy of this repo in your GitHub account, allowing you to set the variables needed to run the deleter.

### Creating a Bluesky app password

Bluesky provides a way to create passwords for individual apps. Doing this is not strictly necessary - you can use your main Bluesky password, but I *highly* recommend creating and using an app password instead.

On Bluesky click **Settings**
Under Advanced click **App passwords**
Click **Add App Password**
Choose a name for the app password ("Constantine", "Hellthread Deleter", etc)
Click **Create app password**

You'll get a pop-up box with a new app password. **Keep this box open. You won't be able to retrieve the password after you close it.** Copy the password to your notes or leave the box open for now. You'll need it in a moment.

### Configuring the delete action

Back on your fork of the repo, click **Settings**

<img width="857" alt="Screenshot 2023-07-05 at 4 16 54 PM" src="https://github.com/cronym/Constantine/assets/858628/532a49cb-26fd-472b-99ed-9d87a0513c76">

On the left side, under **Security**, expand the **Secrets and variables** section.
Click **Actions**

On this page (which should default to the **Secrets** tab), click **New repository secret**

Set the **Name** field to `BLUESKY_APP_PASSWORD`
Paste the app password you generated on Bluesky into the **Value** field
Click **Add secret**

Switch to the **Variables** tab
Click **New repository variable**
Set the **Name** field to `BLUESKY_HANDLE`
Set the **Value** field to your username/handle on Bluesky (e.g. `yourname.bsky.social`)
Click **Add variable**

You can optionally set a 3rd variable to control the maximum number of posts that can be deleted in a single run of the action (the default is 100). Create a variable named `MAX_DELETE_POSTS` and set it to your desired number.


### Running the deleter
Finally, click **Actions** on your fork - you'll be presented with this notice

<img width="774" alt="Screenshot 2023-07-05 at 4 55 41 PM" src="https://github.com/cronym/Constantine/assets/858628/0470184c-138b-4f66-9028-9c4670ea75b1">

Clicking the green button will enable the scheduled deleter workflow, which will begin running every night at midnight.

If you want to test the deleter or start removing posts sooner, you can manually start it:

Click **Actions** from your fork
On the left side, select **Scheduled delete**
Click **Run workflow**
Leave the `main` branch selected
Click **Run workflow**

### Disabling the deleter
From the **Actions** page select the **Scheduled delete** workflow. 
Click the ellipsis on the top right 
<img width="1071" alt="Screenshot 2023-07-05 at 4 59 33 PM" src="https://github.com/cronym/Constantine/assets/858628/0bf77c84-1a90-4fa7-af0b-9125a7529b58">

Click **Disable workflow**


