# Deployment Documentation

## What are the requirements for deploying your code?  
The major requirements for deploying the code are:
1. Database (MongoDB)
2. Code from Git
3. Backend Server (Node)
4. Frontend Server (React)
5. Firebase account and Integration

## What steps must a developer take to deploy your code to production?  
### Start the backend server  
**Step1**: login to render with GitHub account.  
**step2**: click on `New +` button and select `Web Service` from list.  
**step3**: Select `Build and deploy from a Git repository` and click `Next`.  
**step4**: Copy the git repository address and paste in the text field under `Public Git Repository` and hit continue.  
**step5**: Select a name for Server and select `Root Directory` as `server` ; `Runtime` as `Node`;   
**step6**: Add environment variables for database connection string and port.  
**step7**: click on `Create Web Service`.  

### Start the frontend server   
**Step1**: login to render with GitHub account.  
**step2**: click on `New +` button and select `Web Service` from list.  
**step3**: Select `Build and deploy from a Git repository` and click `Next`.  
**step4**: Copy the git repository address and paste in the text field under `Public Git Repository` and hit continue.  
**step5**: Select a name for Server and select `Root Directory` as `talenthunt` ; `Runtime` as `Node`;   
**step6**: click on `Create Web Service`.  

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