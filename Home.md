The Jira Cleaner is a script, written in Typescript. It cleans your entire Atlassian cloud environment from unwanted Jira components life f.e. screens, workflows, etc. as long as they are not assigned/used by another component above in the hierarchy. For example, a screen can only be deleted if it is not assigned to a screen scheme.

## 📋 Step-by-step guide

If you know how to use GitHub and Visual Studio skip this and scroll down to the short version  

### 💺 Set yourself up in TypeScript

1. Install Visual Studio (no add ons needed)
2. Close Visual Studio
3. Install node.js compiler
    1. Make sure the `npm` command works on the Windows terminal
    2. `npm install --save-dev typescript`
    3. `tsc --version` to verify
4. Start Visual Studio
5. Create a typescript project
6. `let message: string = "Hello World!!";`
    
    `console.log(message);`
    
7. Run it with the **Debug** button

### 🔑 Give the script access to your Atlassian environment

1. Install dotenv with `npm install dotenv --save`
2. In the same folder, where the upper script is located: Create a file with the name `.env`
3. Write in this `.env`file *in separate lines* the following in capital letters:
    1. EMAIL=
    2. ATLASSIAN_URL=
    3. API_TOKEN=
4. Save the file
5. Create an API key in your Atlassian environment
    1. Open Jira
    2. Select your account picture on the top right
    3. **Manage account**
    4. On the top bar **Security**
    5. At ***API Token*** select **Create and manage API tokens**
    6. **Create API Token**
    7. Give it a name
    8. Copy the token
    9. Paste it in your file with the name `.env` behind the API_TOKEN= value
    10. Paste your email address, which you use for your Atlassian environment behind the EMAIL= value
    11. Paste your Atlassian URL with the following suffix **/rest/api/3/** behind the ATLASSIAN_URL= value. It then should look something like: `https://yourdomain.atlassian.net/rest/api/3/`
    ****The last / is important!
    12. Save the file

### 📄 Prepare the script

1. Open the script app.ts in this Github repository
2. Copy the entire content in your own app.ts in Visual Studio 
3. In the script navigate to line 344 and uncomment the functions you want to use. Do this by deleting the ‘//’ at the beginning of the line of the function you want to use. You may do this with all functions at once but I recommend doing this one by one for safety reasons.

### 🏎️ Run the script

1. You may either run the script directly with the ▶️-button in Visual Studio
or …
2. Open the Windows command prompt on your computer
    1. Navigate to the directory of your script
    2. Type `tsc app.ts` and press enter
    3. Type `npm app.js` and press enter

Done 🙂

***


## 🚀 Short version

For people, who use Visual Studio and know how to use Git:

1. Pull the repository
2. Install dotenv
3. Paste the following variables in your dotenv file
    1. EMAIL=<your email address for your atlassian environment>
    2. ATLASSIAN_URL=`https://<yourdomain>.atlassian.net/rest/api/3/`
    3. API_TOKEN=<your api token>
4. On the very bottom of the script uncomment the functions you want to use
5. Run the script

Done 🙂


***


Enjoy your clean Atlassian environment ✨

⚠️ Warning: Do not change these methods to delete other components like f.e. fields, issuetypes, etc. It - will - wipe - your - entire - Atlassian - instance of these components, whether they’re in use or not!