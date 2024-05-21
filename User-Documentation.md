# User Documentation  
## UC1: Aspirant Registration  
Goal: As I am new here, I would like to create an account in TalentHunt Job search system.

Actors: Aspirant

Interactions:

Aspirant click on register button.
System ask for personal information like email,  password, Name, Qualification, Education details etc.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/1.1.png)
System checks for any existing accounts with given email , if not find in the system it will create an account for the Aspirant.
It also collects the Aspirant preferences like Expected salary, Preferred organizations etc.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/1.2.png)
Output:

An account will be created for Aspirant in TalentHunt website.
personal information of Aspirant will be stored in database.

## UC2: Employer Registration  
Goal: As I am new here, I would like to create an account in TalentHunt Job search system and post the jobs.

Actors: Employer

Interactions:

Employer click on register button.
System ask for personal information like email,  password, Name etc.
System checks for any existing accounts with given email or phone number, if not find in the system it will create an account for the Employer.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/1.3.png)
It also collects the organization information if already not available in the system etc.
Output:

An account will be created for Employer in TalentHunt website.
personal information of Employer will be stored in database.

## UC3: Aspirant Login  
Goal: As I have an account here, I would like to login into TalentHunt application as Aspirant.

Actors: Aspirant

Interactions:

System ask for Username and Password.
It authenticates the user with Firebase.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/1.4.png)
Output:

Successful authentication redirects the user to Aspirant home page.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/1.5%20.png)
Failure of Authentication results in message asking for correct Username/Password.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/1.7.png)

## UC4: Employer Login  
Goal: As I have an account here, I would like to login into TalentHunt application as Employer.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/1.8.png)
Actors: Employer

Interactions:

System ask for Username and Password.
It authenticates the user with Firebase.
Output:
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/2.2.png)
Successful authentication redirects the user to Employer home page.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/2.1.png)
Failure of Authentication results in message asking for correct Username/Password.

## UC5: Creating a Job  
Goal: As an Employer, I would like to create a Job post in the system so that it is visible to Aspirants as an open position.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/2.3.png)

Actors: Employer

Interactions:

Employer selects an option to create a post.
System asks for Job title, Job Description and other details.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/2.4.png)
Output:

Creates a Job post in TalentHunt, and it is also visible for Aspirants.

## UC6: Search for Job (Aspirant)  
Goal: As an Aspirant, I would like to search for job posted by Employer.

Actors: Aspirant

Interactions:

Aspirant selects an option to search for Job.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/2.5.png)
System shows recommended jobs along with some filter options.
Output:
Aspirant will be able to see all available and Recommended Jobs posted by Employers.
Aspirant can filter the jobs as per his/her requirements.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/2.6.png)

## UC7: Apply for Job (Aspirant)  
Goal: As an Aspirant, I would like to Apply for job.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/2.7.png)

Actors: Aspirant

Interactions:

Aspirant will be given an option for applying the filtered jobs.

Output:
A job application will be created which can be visible to Employer.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/2.8.png)
An Aspirant can apply for any number of jobs.

## UC8: Filter and Shortlist the applications  
Goal: As an Employer, I would like to filter the Aspirants and Shortlist for next round of selection process.
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/3.2.png)

Actors: Employer

Interactions:

Employer will be shown all the Aspirants applied for selected job.
Employer will be given with filters for filter the Applicants
Output:
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/3.2.png)
Aspirants will be shortlisted for the Job by Employer.

## UC9: Track the applications(Aspirant)  
Goal: As an Aspirant, I would like to Track the Selected Application.

Actors: Aspirant

Interactions:

Aspirants can see the Status posted by Employer if application gets shortlisted.
Output:

![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/2.9.png)
Aspirants can see the status of any application from all applied applications.

## UC10: Upload the Resume(Aspirant)  
Goal: As an Aspirant, I would like to upload my resume in my profile for showcasing my skills and present my self.

Actors: Aspirant

Interactions:

Aspirants can upload the resume in their accounts.
Output:
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/3.3.png)
Resume uploaded as part of profile creation.
UC11: Download/View the resume(Employer)
Goal: As an Employer, I would like to view or download the candidates resume.

Actors: Employer

Interactions:
![](https://github.com/S562015/Spring24-GDP1-Team2/blob/main/Final_Submission/demo/sc2/3.4.png)
Employers can see the candidate's resume..
Output:

Employer can see the resume of candidates who applied for job, along with who does not apply for job but eligible for it.