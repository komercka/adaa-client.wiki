# How to report an API Error

To effectively analyze and resolve API errors, it is crucial that error reports contain the following information.
These details will help us accurately identify the issue and quickly find a solution.

## 1. Error Description

- **Error Summary**: A brief description of the error, what happened, and what the expected outcome was.

## 2. Technical Details

### Mandatory

- **Unique Call Identifier**: Include a unique identifier for the API call (`x-correlation-id`), if available, to help trace the specific request.
- **Date and Time**: Specify the date and time when the error occurred.

### Optional (but very helpful)

- **Request Headers**: Provide all headers sent in the request.
- **Request Body**: Include the request body if relevant. Anonymize sensitive information if necessary.
- **HTTP Status Code**: Specify the status code returned by the API (e.g., 200, 404, 500, etc.).
- **Response Body**: Provide the entire response body, if available.
- **Logs and Error Messages**: Attach any logs and error messages from your application or server, if available.
- **Example Request and Response**: If possible, provide a specific example of the request and response that leads to the error.
- **Screenshots**: If the error has a visual element, include screenshots that demonstrate it.

---
Following these guidelines when reporting errors will enable us to identify and resolve issues more quickly and efficiently. Thank you for your cooperation!
