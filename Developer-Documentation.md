# Developer Documentation

## Tools/services used

- Node/Express JS
- React JS
- MongoDB
- Firebase
- Git - Version control
- mui
- Redux


## Directions to set up a development environment

**Step 1:**
Clone the project repository from GitHub.

run below code from git or command prompt(if git is already added to environment variables)
```
git clone https://github.com/S562015/Spring24-GDP1-Team2.git
```
> if it asks for login, use your git account credentials.

**Step 2:**
Create a file with name `.env` in `server` repository.

**Step 3:**
copy the below content in `.env` file and update the connection string for MongoDB.
```
CONNECTION_URL: <Connection String>
PORT: 8000
```
> Note: 
>  To get `Connection String` from MongoDB follow below steps.
>  - login to MongoDB Atlas web UI.
>  - Select `Data Services`.
>  - Scroll down to see `Application Development` section and click on `Get connection string` button.
>  - copy the connection string from step 3.
>   it looks like
> ```
> mongodb+srv://*****:<password>@cluster0.*******.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0
> ```
> - replace the `<password>` with your MongoDB password.

## Directions to run the code for testing  
**Step 1:**
Complete the application setup as shown in above section.

**Step 2:**
Open the repository in VS Code for more readability (Optional)

**Step 3:**  
VS Code  or Command Prompt
- Open a terminal and set path to `server`.
```cmd
cd server
```
- Install dependencies.
```cmd
npm install
```
- Start the server
```cmd
npm start
```
- server will start at port 8000.
- Open another terminal and set path to `talenthunt`.
```cmd
cd talenthunt
```
- Install dependencies.
```cmd
npm install
```
- Start the application
```cmd
npm start
```
- Application will start at port 3000 and redirects to default web application like Google Chrome or Microsoft Edge.