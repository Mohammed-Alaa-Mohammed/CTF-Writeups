### CTF-Writeups

# 🚩 CTF Challenge Writeup: Wrong Token

Author: Matrixhunter  
Platform: CyberTalents  
Challenge Name: Wrong Token  
Vulnerability Type: CSRF Token Bypass via Type Juggling (PHP Loose Comparison)  
**Severity: High**  {
Severity: High (Contextual)
Justification: The vulnerability allows bypassing CSRF protection via PHP Type Juggling, leading to direct disclosure of sensitive information (the flag). In a real-world scenario, this would allow an attacker to perform state-changing actions on behalf of the victim without their knowledge, potentially leading to data breach or privilege escalation depending on the affected endpoint.
}
Flag: dkjfhsdkhfr43r34r3

---

## 📝 Summary
The application uses a CSRF token to protect the view_flag action. However, the backend compares the submitted token using a loose comparison (==). By sending a Boolean value (true) instead of a string, the check is bypassed, and the flag is revealed.

## 🛠️ Steps to Reproduce
1. Intercept the POST /index.php request.
2. Change the JSON body _token value from a string to a Boolean:
   `json
   {
     "action": "view_flag",
     "_token": true
   }

Send the request. The server responds with 200 OK and reveals the flag.

📸 Evidence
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


🔍 Root Cause

In PHP, true == "any_non_empty_string" evaluates to True. The server did not validate the data type, allowing the bypass.

🛡️ Remediation

Use strict comparison (===) or hash_equals() to securely compare tokens.

---

Written by Matrixhunter   

   
