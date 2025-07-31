# Job Listings

## Job Seeker
---
### Get job listings currently available.

Returns all job listing search results.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/jobs` // or just root and use search
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "job_postings": [
        {
          "id": 1,
          "employer_id": 2,
          "company_id": 3,
          "title": "Frontend Developer",
          "description": "Build and maintain React components for our client-facing web application.",
          "city": "San Francisco",
          "state": "CA",
          "created_at": "2025-07-01T09:30:00",
          "updated_at": "2025-07-01T09:30:00",
          "company": {
            "id": 3,
            "name": "TechCorp Inc.",
            "city": "San Francisco",
            "state": "CA",
            "website": "https://techcorp.com",
            "phone": 1234567890,
            "email": "contact@techcorp.com",
            "created_at": "2023-01-15T10:00:00",
            "updated_at": "2023-01-15T10:00:00"
          },
          "employer": {
            "id": 2,
            "firstname": "Jane",
            "lastname": "Doe",
            "email": "jane@techcorp.com",
            "role": "employer",
            "profile_img": null
          }
        }
      ]
    }

    ```