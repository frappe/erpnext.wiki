This is a short guide outlining the steps for contributing to the ERPNext documentation. The docs can be contributed by anyone, not just developers.

## Pre-requisites

<b>Note<b>: Before starting to begin writing/editing/fixing the docs, you must have a little background in the following technologies:

### 1. Frappe

Just like <a href="https://github.com/frappe/erpnext">ERPNext</a>, the <a href="https://erpnext.org" target="_blank">foundation website</a> is a <a href="https://github.com/frappe/frappe">Frappe</a> app. We will be installing the app just like ERPNext on a bench site. This will be used to visually review the changes made to the docs.

In case of a Mac or Linux OS, you can setup Frappe on your laptop/PC by following  <a href="https://github.com/frappe/frappe/wiki#installation" target="_blank">these guides</a>. In case of a Windows machine, you can use a VM to install Frappe.

### 2. Git

Frappe/ERPNext, uses <a href="https://git-scm.com/" target="_blank">Git</a> for revision control. You can learn the basics by referring to a multitude of free online tutorials. You can also brush up your skills on https://try.github.io/

The source code of ERPNext is hosted on GitHub, a hosting service using the Git SCM. Some other popular hosting services are Bitbucket and Gitlab. You can signup [here](https://github.com/join) and create an account for free.

### 3. Markdown

<a href="https://en.wikipedia.org/wiki/Markdown" target="_blank">Markdown</a> is a lightweight markup language (like HTML) which is converted to structurally valid HTML when you see a webpage. Markup lets you format the text much faster than HTML by avoiding the tags and using special symbols for the same. Some parts of this wiki are written in the same way!

Learning markdown is pretty easy and you may have used it unknowingly when formatting messages on <a href="https://faq.whatsapp.com/en/android/26000002/">Whatsapp</a> or on the <a href="https://discuss.erpnext.com">forum</a>.

### 4. Creating your own fork of the foundation application

Getting into jargon, think of a fork as your copy of the application. The fork will be created on your GitHub profile/account just like mine is. This will be referred to as <i>your fork</i> or <i>remote</i> from hereafter.

Okay, now since we're pretty much done with the pre-requisites, let's start contributing some docs!

## Editing Docs on GitHub

This method is to be used <b>strictly<b> in the case of editing the text of a particular page like say, adding more sentences or paragraph, fixing spelling mistakes, fixing the link of an image or webpage, add missing link in the index etc.

This cannot be used when you need to add a new page or a new image.

### 1. Locate the page to be edited 

You can do this by simply clicking on the link saying <i>Improve this page</i>


     <img src="https://i.imgur.com/9r03wot.png" alt="ERPNext Documentation"/>


Alternative, you can go directly to the GitHub repo where the documentation is hosted: https://github.com/erpnext/foundation

### 2. Edit the page 

After clicking the link, you will be taken to the specific page on GitHub which you can edit by clicking on the Pencil icon:


     <img src="https://i.imgur.com/G4L7me6.png" alt="ERPNext Documentation"/>



     <img src="https://i.imgur.com/rxLn3cm.png" alt="ERPNext Documentation"/>


### 3. Sending Pull Request

Once the changes have been made, click on the green button at the very bottom saying <i>Propose File Change</i> and raise a pull request.


    <img src="https://i.imgur.com/DgD095Y.png" alt="ERPNext Documentation"/>


And there you go. You have raised a pull request to make changes to the documentation!

## Making Changes to Files Locally

Following are the steps to make changes in the documentation locally:

### 1. Download the Foundation App

Recently, the foundation app is downloaded alongside ERPNext. However, in case you have deleted it or it not present in your apps folder, you can download the same.

Run the following commands in your frappe-bench folder via terminal:

To check if the foundation app is present in your apps folder type `ls apps`

The response should look like following (view will change depending on the OS):


<img src="https://i.imgur.com/dogs6tu.png" alt="ERPNext Documentation"> 


If you do not see _foundation_ anywhere, you can call it simply by the following command:

`bench get-app https://github.com/erpnext/foundation`

This will download the foundation app within your apps folder.

In the same manner, we will download the frappe_theme app which contains the theming of the website.

`bench get-app frappe_theme`

### 2. Install New Site And The App

Our next step is to simply create a new site and install both apps on them. First, we need to start bench in a different tab of the terminal with `bench start`. Coming back to the previous tab run the following commands to create a new site and install the apps on the same.

`bench new-site site-name` <br>
`bench --site site-name install-app foundation` <br>
`bench --site site-name install-app frappe_theme` <br>

You can go to your hosts file to add the new site name to the same. Refer to <a href="https://github.com/frappe/frappe/wiki/The-Hitchhiker%27s-Guide-to-Installing-Frapp%C3%A9-on-Linux-OS/_edit#site-based-multi-tenancy" target="_blank">this</a> link for the same.

Go to your browser and visit the new site created by typing the site name in the address bar: site-name:8000.

Congratulations. You are now running the foundation website on your local bench!


     <img src="https://i.imgur.com/xacuhqu.png" alt="ERPNext Foundation Website">


### 3. Edit the docs

For beginning to edit the docs, it is best to create a separate branch where these changes are made. You can learn more about Git Branches <a href="https://git-scm.com/book/en/v1/Git-Branching-What-a-Branch-Is">here</a>. When you create a separate branch, any changes made here will not affect the master (or main) branch.

To create new branch, follow the following steps:

`cd apps/foundation` This will take you to the foundation directory from frappe-bench
`git branch branch-name` Creating a new branch 
`git checkout branch-name` Switch to new-branch from master branch

The next step is to edit the .md files. You can use any code editor available online such as VS Code, Atom, Sublime Text, or Vim. 


     <img src="https://i.imgur.com/vkzJFKA.png" alt="Editing ERPNext Docs Locally">


When adding a new page, make sure to add the title in the index.txt file. This will add the page in the index listing of the directory.

<b>Golden Rule: Whenever in doubt, refer to the existing pages.</b>

In the same manner, when adding the documentation for a module (like how Accounting is), make sure to add the index.md page, which is the basic introduction of the module which will again the index.txt for the individual pages/topics under the same.

If you're adding any new images, you add them in the docs/assets directory which has folder for each module.

Once this is done, you can review your changes by refreshing the documentation page on your browser.

<b>Note:</b>Be sure to add the following to your common_site_config.json/site_config.json file so the changes are loaded immediately and you do not have to restart bench for viewing the changes:

<code>
"disable_website_cache": 1,
</code>
<br>
<code>"developer_mode": 1,
</code></br>

### 4. Commit Changes

Once the changes are made and you are satisfied with the same, you need to commit those changes. Run these commands in the foundation app folder:

`git add .` Preparing modified file for commit<br>
`git commit -m 'enter commit message here'` Commit the changes. Save in local repository<br>

Once these changes are committed, you are near to making a pull request, the final step of making the contribution.

### 5. Push to your remote

Now that the changes have been saved, it is time to push it to your remote repository on GitHub. We will use a simple git push command for the same:

'git push https://github.com/myaccount/foundation branch-name'

<b>Note:</b> You can also create a new remote name instead of writing down the full address. Refer <a href="https://help.github.com/articles/adding-a-remote/">this</a> link for more information.

### 6. Making the Pull Request


This is a short guide outlining the steps for contributing to the ERPNext documentation. The docs can be contributed by anyone, not just developers.

## Pre-requisites

 <b>Note<b>: Before starting to begin writing/editing/fixing the docs, you must have a little background in the following technologies:

### 1. Frappe

Just like <a href="https://github.com/frappe/erpnext">ERPNext</a>, the <a href="https://erpnext.org" target="_blank">foundation website</a> is a <a href="https://github.com/frappe/frappe">Frappe</a> app. We will be installing the app just like ERPNext on a bench site. This will be used to visually review the changes made to the docs.

In case of a Mac or Linux OS, you can setup Frappe on your laptop/PC by following  <a href="https://github.com/frappe/frappe/wiki#installation" target="_blank">these guides</a>. In case of a Windows machine, you can use a VM to install Frappe.


### 2. Git

Frappe/ERPNext, uses <a href="https://git-scm.com/" target="_blank">Git</a> for revision control. You can learn the basics by referring to a multitude of free online tutorials. You can also brush up your skills on https://try.github.io/

The source code of ERPNext is hosted on GitHub, a hosting service using the Git SCM. Some other popular hosting services are Bitbucket and Gitlab. You can signup [here](https://github.com/join) and create an account for free.

### 3. Markdown

<a href="https://en.wikipedia.org/wiki/Markdown" target="_blank">Markdown</a> is a lightweight markup language (like HTML) which is converted to structurally valid HTML when you see a webpage. Markup lets you format the text much faster than HTML by avoiding the tags and using special symbols for the same. Some parts of this wiki are written in the same way!

Learning markdown is pretty easy and you may have used it unknowingly when formatting messages on <a href="https://faq.whatsapp.com/en/android/26000002/">Whatsapp</a> or on the <a href="https://discuss.erpnext.com">forum</a>.

### 4. Creating your own fork of the foundation application

Getting into jargon, think of a fork as your copy of the application. The fork will be created on your GitHub profile/account just like mine is. This will be referred to as <i>your fork</i> or <i>remote</i> from hereafter.

Okay, now since we're pretty much done with the pre-requisites, let's start contributing some docs!

## Editing Docs on GitHub

This method is to be used <b>strictly<b> in the case of editing the text of a particular page like say, adding more sentences or paragraph, fixing spelling mistakes, fixing the link of an image or webpage, add missing link in the index etc. 

This cannot be used when you need to add a new page or a new image.

### 1. Locate the page to be edited 

You can do this by simply clicking on the link saying <i>Improve this page</i>



     <img src="https://i.imgur.com/9r03wot.png" alt="ERPNext Documentation"/>


Alternative, you can go directly to the GitHub repo where the documentation is hosted: https://github.com/erpnext/foundation

### 2. Edit the page 

After clicking the link, you will be taken to the specific page on GitHub which you can edit by clicking on the Pencil icon:


     <img src="https://i.imgur.com/G4L7me6.png" alt="ERPNext Documentation"/>



     <img src="https://i.imgur.com/rxLn3cm.png" alt="ERPNext Documentation"/>


### 3. Sending Pull Request

Once the changes have been made, click on the green button at the very bottom saying <i>Propose File Change</i> and raise a pull request.


    <img src="https://i.imgur.com/DgD095Y.png" alt="ERPNext Documentation"/>


And there you go. You have raised a pull request to make changes to the documentation!

## Making Changes to Files Locally

Following are the steps to make changes in the documentation locally:

### 1. Download the Foundation App

Recently, the foundation app is downloaded alongside ERPNext. However, in case you have deleted it or it not present in your apps folder, you can download the same.

Run the following commands in your frappe-bench folder via terminal:

To check if the foundation app is present in your apps folder type `ls apps`

The response should look like following (view will change depending on the OS):


    <img src="https://i.imgur.com/dogs6tu.png" alt="ERPNext Documentation"> 


If you do not see _foundation_ anywhere, you can call it simply by the following command:

`bench get-app https://github.com/erpnext/foundation`

This will download the foundation app within your apps folder.

In the same manner, we will download the frappe_theme app which contains the theming of the website.

`bench get-app frappe_theme`

### 2. Install New Site And The App

Our next step is to simply create a new site and install both apps on them. First, we need to start bench in a different tab of the terminal with `bench start`. Coming back to the previous tab run the following commands to create a new site and install the apps on the same.

`bench new-site site-name` <br>
`bench --site site-name install-app foundation` <br>
`bench --site site-name install-app frappe_theme` <br>

You can go to your hosts file to add the new site name to the same. Refer to <a href="https://github.com/frappe/frappe/wiki/The-Hitchhiker%27s-Guide-to-Installing-Frapp%C3%A9-on-Linux-OS/_edit#site-based-multi-tenancy" target="_blank">this</a> link for the same.

Go to your browser and visit the new site created by typing the site name in the address bar: site-name:8000.

Congratulations. You are now running the foundation website on your local bench!


     <img src="https://i.imgur.com/xacuhqu.png" alt="ERPNext Foundation Website">


### 3. Edit the docs

For beginning to edit the docs, it is best to create a separate branch where these changes are made. You can learn more about Git Branches <a href="https://git-scm.com/book/en/v1/Git-Branching-What-a-Branch-Is">here</a>. When you create a separate branch, any changes made here will not affect the master (or main) branch.

To create new branch, follow the following steps:

`cd apps/foundation` This will take you to the foundation directory from frappe-bench
`git branch branch-name` Creating a new branch 
`git checkout branch-name` Switch to new-branch from master branch

The next step is to edit the .md files. You can use any code editor available online such as VS Code, Atom, Sublime Text, or Vim. 


     <img src="https://i.imgur.com/vkzJFKA.png" alt="Editing ERPNext Docs Locally">


When adding a new page, make sure to add the title in the index.txt file. This will add the page in the index listing of the directory.

<b>Golden Rule: Whenever in doubt, refer to the existing pages.</b>

In the same manner, when adding the documentation for a module (like how Accounting is), make sure to add the index.md page, which is the basic introduction of the module which will again the index.txt for the individual pages/topics under the same.

If you're adding any new images, you add them in the docs/assets directory which has folder for each module.

Once this is done, you can review your changes by refreshing the documentation page on your browser.

<b>Note:</b>Be sure to add the following to your common_site_config.json/site_config.json file so the changes are loaded immediately and you do not have to restart bench for viewing the changes:
<code>
"disable_website_cache": 1,
</code>
<br>
<code>"developer_mode": 1,
</code></br>

### 4. Commit Changes

Once the changes are made and you are satisfied with the same, you need to commit those changes. Run these commands in the foundation app folder:

`git add .` Preparing modified file for commit<br>
`git commit -m 'enter commit message here'` Commit the changes. Save in local repository<br>

Once this changes are committed, you are near to making a pull request, the final step of making the contribution.

### 5. Push to your remote

Now that the changes have been saved, it is time to push it to your remote repository on GitHub. We will use a simple git push command for the same:

'git push https://github.com/myaccount/foundation branch-name'

<b>Note:</b> You can also create a new remote name instead of writing down the full address. Refer <a href="https://help.github.com/articles/adding-a-remote/">this</a> link for more information.

### 6. Making the Pull Request

Once these changes have been pushed to the remote, you will see a green button (saying Compare & Pull Request) on your remote's page to make a pull request:


     <img src="https://i.imgur.com/h7NUr4m.png" alt="Making pull request"/>


Clicking on the option will take you to the pull request screen where you can write the description for the same.

Here, do define in brief what changes you have made. Adding images (before and after) do help.

<b>Note:</b>In case of translations, it would be great if they can be verified by another user or someone on the forum. This will help us deliver a better experience to users worldwide

And voila! You have made a contribution to ERPNext!


     <img src="https://media1.tenor.com/images/91f093ad6b37a772095ed400a12bd946/tenor.gif" alt="Seinfeld Gif"/>



Once these changes have been pushed to the remote, you will see a green button (saying Compare & Pull Request) on your remote's page to make a pull request:


     <img src="https://i.imgur.com/h7NUr4m.png" alt="Making pull request"/>


Clicking on the option will take you to the pull request screen where you can write the description for the same.

Here, do define in brief what changes you have made. Adding images (before and after) do help.

<b>Note:</b>In case of translations, it would be great if they can be verified by another user or someone on the forum. This will help us deliver a better experience to users worldwide

And voila! You have made a contribution to ERPNext!



