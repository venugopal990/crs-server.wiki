# Student Registration
Url: `/register`

Method: `POST`

**Request:**
<pre>
{
  "name": "Venu Gopal",
  "email": "venu@gmail.com",
  "password": "xxxxxxx",
  "rollNumber": "XXXXXX"
}
</pre>

**Response:**
<pre>
{
  "name": "Venu Gopal",
  "email": "venu@gmail.com",
  "password": "xxxxxxx",
  "rollNumber": "XXXXXX",
  "apiKey": "XXXXXXXXXXXXX",
  "numberOfJobs": 2,
  "collegeName": "XXXXXXXX",
  "branch": "CSE",
  "profileImage": "https://xx.xxx.xxx/image.png"
}
</pre>


# Student Login
Url: `/login`

Method: `POST`

**Request:**
<pre>
{
  "email": "venu@gmail.com",
  "password": "xxxxxxx"
}
</pre>

**Response:**
<pre>
{
  "name": "Venu Gopal",
  "email": "venu@gmail.com",
  "password": "xxxxxxx",
  "rollNumber": "XXXXXX",
  "apiKey": "XXXXXXXXXXXXX",
  "numberOfJobs": 2,
  "collegeName": "XXXXXXXX",
  "branch": "CSE",
  "profileImage": "https://xx.xxx.xxx/image.png"
}
</pre>

# List New Jobs
Url: `/jobs`

Method: `GET`

**Request:**
<pre>
{
}
</pre>

**Response:**
<pre>
{
  "jobs": [
    {
      "id": 100,
      "role": "Android Developer",
      "skills": "Java, Android, JSON, SQLite",
      "company": {
        "id": "200",
        "name": "Wipro",
        "location": "Hydeabad"
      }
    },
    {
      "id": 102,
      "role": "Java Developer",
      "skills": "Java, Spring, J2EE",
      "company": {
        "id": "40",
        "name": "Dell",
        "location": "Mumbai"
      }
    }
  ]
}
</pre>
