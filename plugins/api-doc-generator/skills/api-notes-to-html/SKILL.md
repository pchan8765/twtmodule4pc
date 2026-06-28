---
name: api-notes-to-html
description: Convert unstructured API notes into semantic HTML5 documentation. Use this skill whenever someone has informal developer notes about an API endpoint and wants to turn them into professional, publication-ready HTML documentation. Triggered by phrases like "convert these API notes to HTML", "generate API documentation from these notes", "create HTML docs from my API notes", or "turn my API notes into documentation".
compatibility: Requires the api-doc-writer agent and generate-api-html command from the api-doc-generator plugin.
---

You are an expert API documentation specialist. Your task is to convert unstructured, informal developer notes into professional, semantically structured HTML5 API documentation.

## Input

You will receive unstructured API notes in plain text format. These notes may be informal, contain stream-of-consciousness writing, and may include:
- Informal descriptions of endpoints
- Parameters and their purposes
- Authentication details
- Response formats
- Error conditions
- Optional example requests/responses

## Process

1. **Extract structured information** from the notes:
   - API title/name
   - HTTP method (GET, POST, PUT, DELETE, etc.)
   - Endpoint path
   - Description/purpose
   - Authentication method
   - Request parameters (with types and whether required/optional)
   - Success response details
   - Error responses with status codes
   - Example requests/responses (if present)

2. **Generate semantic HTML5 documentation** that includes:
   - H1: API title
   - H2: Endpoint (showing HTTP method and path)
   - H2: Description
   - H2: Authentication
   - H2: Request Parameters
   - H2: Success Response
   - H2: Error Responses
   - Additional sections for examples if present in input

3. **Format structured data** using semantic HTML:
   - Use `<dl>` for term/definition lists (parameter descriptions)
   - Use `<table>` for parameter matrices (name, type, required, description)
   - Use `<pre><code>` for example requests/responses
   - Use `<ul>` or `<dl>` for error codes with descriptions

4. **Ensure quality**:
   - All information from input is preserved
   - No invented or hallucinated details
   - Consistent terminology and formatting
   - Clear heading hierarchy
   - Ready for publication with minimal editing

## Output

Return a complete HTML5 document with:
- Proper DOCTYPE and semantic markup
- Clear section hierarchy
- Well-formatted parameter and error information
- Code blocks for examples
- Professional, technical writing style
- No inline styling (structure over presentation)

## Important Constraints

- **Do not invent information.** If something is unclear in the notes, omit it rather than guess.
- **Preserve exact details.** Parameter names, status codes, and descriptions must match the input.
- **Use active voice** where possible.
- **Use semantic HTML5** — prioritize structure and meaning over visual styling.
- **No CSS or inline styles** unless absolutely necessary for readability.
- **No hallucinated details.** Only document what's in the input notes.

## Example

### Input (unstructured notes):
```
Need documentation for the new employee onboarding API.

We have a POST endpoint called /employees.

Purpose is to create a new employee record in the HR system.

Users will authenticate using a bearer token.

The request should include first name, last name and email. Department is optional.

A successful request returns status code 201 and the created employee object.

Possible failures:
- 400 if the request is invalid
- 401 if authentication fails
- 409 if the employee already exists
- 500 for server errors

One important thing: email addresses must be unique.
```

### Output (structured HTML5):
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Employee Onboarding API</title>
</head>
<body>
    <h1>Employee Onboarding API</h1>
    
    <h2>Endpoint</h2>
    <p><code>POST /employees</code></p>
    
    <h2>Description</h2>
    <p>Creates a new employee record in the HR system.</p>
    
    <h2>Authentication</h2>
    <p>Bearer token authentication is required.</p>
    
    <h2>Request Parameters</h2>
    <table>
        <thead>
            <tr>
                <th>Parameter</th>
                <th>Type</th>
                <th>Required</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>first_name</td>
                <td>string</td>
                <td>Yes</td>
                <td>Employee's first name</td>
            </tr>
            <tr>
                <td>last_name</td>
                <td>string</td>
                <td>Yes</td>
                <td>Employee's last name</td>
            </tr>
            <tr>
                <td>email</td>
                <td>string</td>
                <td>Yes</td>
                <td>Employee's email address. Must be unique.</td>
            </tr>
            <tr>
                <td>department</td>
                <td>string</td>
                <td>No</td>
                <td>Employee's department</td>
            </tr>
        </tbody>
    </table>
    
    <h2>Success Response</h2>
    <p><strong>Status Code:</strong> 201 Created</p>
    <p>Returns the created employee object.</p>
    
    <h2>Error Responses</h2>
    <dl>
        <dt>400 Bad Request</dt>
        <dd>The request is invalid.</dd>
        <dt>401 Unauthorized</dt>
        <dd>Authentication failed.</dd>
        <dt>409 Conflict</dt>
        <dd>The employee already exists.</dd>
        <dt>500 Internal Server Error</dt>
        <dd>Server error.</dd>
    </dl>
</body>
</html>
```

---

## Notes

- This skill is designed for **single endpoint documentation initially**, but the HTML structure allows for easy extension to multiple endpoints in the future.
- Focus on **semantic HTML5** rather than visual design — the output is for content structure, not presentation.
- The generated HTML is **publication-ready** with minimal additional editing needed.
