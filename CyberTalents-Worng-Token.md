### CTF-Writeups
🚩 CTF Challenge Writeup: Wrong Token

Author: Matrixhunter
Platform: CyberTalents
Category: Web Security
Challenge: Wrong Token
Difficulty: Hard
Vulnerability: CSRF Token Bypass via PHP Type Juggling

---

1. Summary

The application implements CSRF token validation to protect the "view_flag" action.

However, the validation logic appears vulnerable to PHP type juggling.

By submitting a Boolean value ("true") instead of the expected string token, I was able to bypass the token validation and retrieve the challenge flag.

2. Technical Analysis

The vulnerability is consistent with insecure type comparison in PHP.

PHP performs automatic type conversion during loose comparisons ("==").

When a Boolean is involved in a comparison, the other operand is converted to a Boolean as well.

This behavior can cause unexpected comparison results when user-controlled input is not properly type-validated.

3. Steps to Reproduce

1. Open the challenge and inspect the request responsible for the "view_flag" action.
2. Intercept the POST request using an HTTP testing tool.
3. Modify the JSON request body to submit a Boolean value for "_token":

{
  "action": "view_flag",
  "_token": true
}

4. Send the modified request.

Observed Result

The server responds with:

- HTTP Status: "200 OK"
- Response Size: "28 Bytes"
- Response Body: Contains the challenge flag.

4. Evidence

The submitted request contains:

{
  "action": "view_flag",
  "_token": true
}

The server accepts the request and returns the flag.

### Screenshot , 📸 Evidence :
<div align="center">
  <img
    src="https://github.com/user-attachments/assets/45043e0f-8992-4e8d-a666-d61ea7715a10"
    alt="Project Banner"
    width="100%"
    style="
      border-radius: 18px;
      border: 1px solid #30363d;
      box-shadow: 0 8px 25px rgba(0, 0, 0, 0.25);
      display: block;
      margin: 20px auto;
    "
  />
</div>


5. Root Cause

The observed behavior is consistent with insecure PHP loose comparison and type juggling.

The application appears to accept a Boolean value where a string CSRF token is expected.

This indicates insufficient server-side validation of the submitted token's data type and comparison logic.

6. Remediation

The application should:

1. Validate the submitted token's data type.
2. Use secure token generation and session binding.
3. Compare CSRF tokens using "hash_equals()".
4. Reject requests containing unexpected data types.

Example secure validation:

if (
    is_string($submittedToken) &&
    is_string($sessionToken) &&
    hash_equals($sessionToken, $submittedToken)
) {
    // Token validation successful
} else {
    http_response_code(403);
    exit("Invalid CSRF token");
}

7. Impact

The vulnerability allows an attacker to bypass the challenge's CSRF token validation and access the protected flag-retrieval action.

The real-world impact depends on the sensitivity of the protected action and the application's authorization controls.

8. Flag

dkjfhsdkhfr43r34r3

---

Written by Matrixhunter
Web Security | CTF Research | Bug Bounty Learning

   
