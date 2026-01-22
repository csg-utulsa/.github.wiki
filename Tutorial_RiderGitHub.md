# Tutorial: Cloning a GitHub Repository in JetBrains Rider

This tutorial will guide you through connecting **JetBrains Rider** to GitHub and cloning an existing repository to your local machine.

---

## ✅ Before You Begin

You must have **already completed one of the following**:

- Created your own GitHub repository  
- **OR**
- Accepted a **GitHub Classroom assignment**, which creates a repository for you

If you do not yet have a repository, stop here and complete that step first.

---

## 1️⃣ Open JetBrains Rider

1. Launch **JetBrains Rider**
2. You should see the **Welcome screen**

---

## 2️⃣ Connect JetBrains Rider to GitHub

1. On the **Welcome screen**, look in the **bottom-left corner**
2. Click **Configure**
3. From the dropdown, select **Settings**

### Inside the Settings window:

4. In the left panel, expand **Version Control**
5. Select **GitHub**
6. Click **Add Account**
7. Choose **Log In via GitHub**
8. Your web browser will open:
   - Log into GitHub if prompted
   - **Authorize JetBrains** to access your account
9. Return to Rider once authorization is complete
10. Click **Apply** (if available), then **OK** to close the Settings window

Rider is now connected to your GitHub account.

---

## 3️⃣ Clone a Repository

1. Back on the **Welcome screen**
2. Click **Clone Repository** (top-right corner)

---

## 4️⃣ Copy the Correct GitHub Repository URL

>[!CAUTION]
>**Do NOT copy the URL from the browser address bar**

1. Open your repository on **GitHub**
2. Click the green **Code** button
3. Ensure **HTTPS** is selected
4. Click **Copy** to copy the repository URL
   - *Example: `https://github.com/username/repository-name.git`*


5. Paste this URL into the **URL** field in JetBrains Rider

---

## 5️⃣ Set the Project Directory

>[!WARNING]
> **Do NOT leave the directory set to the default location**

1. In Rider, set the **Directory** field to a location you can easily find
2. Make sure you know **exactly where the project is being stored**

>[!IMPORTANT] 
> ### Required Directory Structure for CSG Students
> `D:\Students\YourName\CSGXXX\<repoName>`
>Replace:
> - `YourName` with your full name
> - `CSGXXX` with your course number
> - `<repoName>` with the **exact name of your GitHub repository**


---

## 6️⃣ Clone the Repository

1. Verify:
   - GitHub account is connected
   - Repository URL is correct
   - Directory path is correct
2. Click **Clone**

JetBrains Rider will download the repository and open it automatically.

---

## 🎉 Done!

Your GitHub repository is now:

- Cloned to your local machine
- Open in JetBrains Rider
- Ready for development

---

## ⚠️ Common Issues

- Copied the URL from the address bar instead of **Code → HTTPS**
- Project cloned into the wrong directory
- GitHub account not authorized in Rider