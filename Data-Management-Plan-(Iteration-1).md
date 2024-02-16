# Data Management Plan (Iteration 1)
Data management is one of the crucial part for building any application. TalentHunt is using NoSQL database(Non-Relational) for Data maintenance. we are using following collections for managing data.
they are:
- Aspirant : This collection holds the data related to Aspirant and their preferences.
- Organization : This collection holds the data related to Organization.
- Employer : This collection stores the information of Employers related to an Organization. An Organization can have more than one employer.
- Jobs : This collection stores the information of jobs posted by individual employers.
- Application : This collection is for storing the information of Job applications applied by a Aspirant. one document can store information of one Job applied by one Aspirant.

## Aspirant
This collection stores the personal information of the Aspirant like Name, Date of Birth, Highest Qualification, Address. and Education history as list of all attended schools with Name, Major, Start date, End date and Grade etc. This collection also stores the personal or Contact information like e-Mail id, Phone number, Skill set with level of proficiency. Finally It also stores the personalized preferences of the candidate like Expected Minimum and Maximum salaries, and preferred organizations etc.

| Field                  | Type           | Description                                                      |
| :--------------------- | :------------- | :--------------------------------------------------------------- |
| FirstName              | String         | First Name of the Aspirant                                       |
| LastName               | String         | Last Name of the Aspirant                                        |
| DateOfBirth            | Date           | Date of Birth of the Aspirant                                    |
| Qualification          | String         | Highest qualification of the Aspirant                            |
| Address.Line1          | String         | Line 1 of Address                                                |
| Address.Line2          | String         | Line 2 of Address                                                |
| Address.City           | String         | City Name                                                        |
| Address.State          | String         | State Name                                                       |
| Address.ZIP            | String         | Zip code of the Aspirant                                         |
| Education.SchoolName   | String         | School Name of the Aspirant                                      |
| Education.Degree       | String         | Degree of the Aspirant (B.Tech, M.Tech, MS etc)                  |
| Education.Major        | String         | Major of the Aspirant                                            |
| Education.Grade        | String         | Grade of the Aspirant for the above major                        |
| Education.From         | Date(MMM-yyyy) | State date of the Degree                                         |
| Education.To           | Date(MMM-yyyy) | End date of the Degree                                           |
| Skills.Skill           | String         | list of skills                                                   |
| Skills.Level           | String         | level if the above skills. i.e., ["Expert", "Moderate", "Basic"] |
| Email                  | String         | e-mail of the Aspirant                                           |
| Phone                  | String         | Mobile number of the Aspirant                                    |
| ApplicationDate        | Date           | Application submitted date. default to Current date.             |
| ExpectedSalary.Minimum | Number         | Expected minimum salary of the Aspirant                          |
| ExpectedSalary.Maximum | Number         | Expected Maximum salary of the Aspirant                          |
| PreferredOrganizations | String         | List of preferred organizations of the Aspirant                  |





### Aspirant Schema
```BSON
{
  firstName: {
    type: String,
    required: true,
  },
  lastName: {
    type: String,
    required: true,
  },
  dateOfBirth: {
    type: Date,
    required: true,
  },
  qualification: {
    type: Date,
    required: true,
  },
  address: {
    line1: {
      type: String,
      required: true,
    },
    line2: {
      type: String,
    },
    city: {
      type: String,
      required: true,
    },
    state: {
      type: String,
      Required: true,
    },
    zip: {
      type: String,
    },
  },
  education: [
    {
      schoolName: {
        type: String,
      },
      degree: {
        type: String,
      },
      major: {
        type: String,
      },
      grade: {
        type: Number,
      },
      from: {
        type: Date,
        format: "MMM-yyyy",
      },
      to: {
        type: Date,
        format: "MMM-yyyy",
      },
    },
  ],
  skills: [
    {
      skill: {
        type: String,
      },
      level: {
        type: String,
        enum: ["Expert", "Moderate", "Basic"],
      },
    },
  ],
  email: {
    type: String,
  },
  phone: {
    type: String,
  },
  applicationDate: {
    type: Date,
    default: Date.now,
  },
  expectedSalary: {
    minimum: {
      type: Number,
    },
    maximum: {
      type: Number,
    },
  },
  preferredOrganizations: [
    {
      type: String,
    },
  ],
}
```

## Organization

### Organization Schema
```BSON
{
  organizationName: {
    type: String,
    required: true,
  },
  location: {
    type: String,
    required: true,
  },
  description:{
    type: String,
  }
}
```

## Employer

### Employer Schema
```BSON
{
  organizationId: {
    type: String,
    required: true,
  },
  firstName : {
    type: String,
    required: true,
  },
  lastName: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
  },
  userName: {
    type: String,
    required: true,
  },
  password: {
    type: String,
    required: true,
  },
  role:{
    type: String,
    required: true,
  }
 
}
```

## Jobs

### Jobs Schema
```BSON
{
  employerId: {
    type: String,
    required: true,
  },
  title: {
    type: String,
    required: true,
  },
  qualificationRequired:{
    type: String,
    required: true,
  },
  jobDescription:{
    type: String,
    required: true,
  }
}
```


## Application

### Application Schema
```BSON
{
  aspirantId: {
    type: String,
    required: true,
  },
  jobId: {
    type: String,
    required: true,
  },
  applicationDate:{
    type: Date,
    required: true,
  },
  status:{
    type: String,
  }
}
```