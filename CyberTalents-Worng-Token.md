### CTF-Writeups

# 🚩 CTF Challenge Writeup: Wrong Token

Author: Matrixhunter  
Platform: CyberTalents  
Challenge Name: Wrong Token  
Vulnerability Type: CSRF Token Bypass via Type Juggling (PHP Loose Comparison)  
Severity: High  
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

<img width="1280" height="960" alt="EndPoint" src="https://github.com/user-attachments/assets/5065f0b1-651b-4eef-913d-1e621eb4a18b" />


🔍 Root Cause

In PHP, true == "any_non_empty_string" evaluates to True. The server did not validate the data type, allowing the bypass.

🛡️ Remediation

Use strict comparison (===) or hash_equals() to securely compare tokens.

---

Written by Matrixhunter   

   
