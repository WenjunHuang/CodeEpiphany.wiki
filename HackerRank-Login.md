### **How to Log in to HackerRank in Code Epiphany**  
There are two login methods for HackerRank: **via Cookie** and **via Browser**.

---

## **Login via Cookie**  

### Step 1: Log in to HackerRank  
- Open your browser and log in to HackerRank using your account credentials.  
![HackerRank Login](https://cdn.jsdelivr.net/gh/WenjunHuang/CodeEpiphanyFiles@0.1/hackerrank_login.png)

---

### Step 2: Copy the Cookie Header  
1. Open your browser’s developer tools:  
   - On most browsers, press `F12` or right-click the page and select **Inspect**.  
2. Go to the **Network** tab.  
3. Select any network request from the list and locate the **Cookie** header in the request details.  
4. Copy the entire value of the **Cookie** header.  

![Copy Cookie Header](https://cdn.jsdelivr.net/gh/WenjunHuang/CodeEpiphanyFiles@0.1/hackerrank_login_cookie.png)

---

### Step 3: Paste the Cookie Header in Code Epiphany  
1. Open the login dialog in Code Epiphany.  
2. Paste the copied **Cookie** header value into the input field.  
3. Click the **OK** button to complete the login process.  

![Paste Cookie Header](https://cdn.jsdelivr.net/gh/WenjunHuang/CodeEpiphanyFiles@0.1/hackerrank_login_cookie_input.png)

---

Here’s a refined version of your **Login via Browser** instructions for clarity and professionalism:

---

## **Login via Browser**  

### Step 1: Open the Login Interface  
- Open **Code Epiphany** and navigate to the login interface.  
- Select the **Login via Browser** tab.  
  ![Login via Browser](https://cdn.jsdelivr.net/gh/WenjunHuang/CodeEpiphanyFiles@0.1/hackerrank_login_browser.png)

---

### Step 2: Authenticate Using the Built-in Browser  
- Use the built-in browser to log in to your HackerRank account by entering your credentials.

---

### Step 3: Complete the Login  
- Once logged in, your session will be saved automatically, allowing you to start solving problems without further action.

---

### **Note**  
- The IntelliJ IDEA platform uses the JCEF browser engine, which is not supported by Google for authentication. As a result, **Login via Browser** may not work with Google accounts.

---

### **Notes**  
- For Cookie Login, ensure the Cookie header is copied in its entirety without extra spaces or formatting errors. Note that some browsers, like Firefox DevTools, may truncate long cookie values with '...'. Be sure to expand and copy the full value.  
- For **Browser Login**, ensure your credentials are entered correctly during the login process.

This refined version organizes the instructions clearly and integrates the "Login via Browser" section for completeness.