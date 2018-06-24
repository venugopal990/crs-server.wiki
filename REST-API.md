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
