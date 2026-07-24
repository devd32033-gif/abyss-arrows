# Google Play Console - Step-by-Step Questionnaire Guide

Use these answers to quickly complete the "App Content" and "Content Rating" sections of the Google Play Console for **Abyss Arrows**.

---

## 1. App Content Section (Task List)

Go to **Policy and programs > App content** and complete these tasks:

### 🛡️ Privacy Policy
- **URL**: `https://yourusername.github.io/your-repo-name/privacy.html` (Use your actual GitHub Pages link).

### 📺 Ads
- **Question**: Does your app contain ads?
- **Answer**: **Yes, my app contains ads**.

### 📱 Advertising ID
- **Question**: Does your app use advertising ID?
- **Answer**: **Yes** *(Because AdMob and Facebook SDKs rely on it)*.
- **Why do you need to use an advertising ID?**: Select **Advertising or marketing** and **Analytics**.

### 🔑 App Access
- **Answer**: **All functionality is available without special access**. (Since you have no login system).

### 🎯 Content Rating (IARC Questionnaire)
1. **Category**: Select **Game**.
2. **Violence**: NO (No blood, no Gore).
3. **Fear**: NO (No horror content).
4. **Sexuality**: NO.
5. **Simulated Gambling**: NO.
6. **Interaction**: 
   - Does users interact/share info? **NO**.
   - Does app share location? **NO**.
   - Does app allow digital purchases? **NO** (unless you added IAP later).
7. **Miscellaneous**:
   - Does app have Nazi symbols? **NO**.
   - Is it a web browser? **NO**.

### 👶 Target Audience and Content
1. **Target Age Groups**: Select **13-15**, **16-17**, and **18 and over**.
2. **Appeal to Children**: 
   - Could your store listing unintentionally appeal to children? **NO**. 
   *(Note: Choosing 13+ is much easier for AdMob compliance. If you choose under 13, you must use special AdMob settings).*

### 📰 News Apps
- **Answer**: **No**.

### 🦠 COVID-19 Contact Tracing
- **Answer**: **My app is not a publicly available COVID-19 contact tracing or status app**.

### 📊 Data Safety (AdMob Collection)
*Since you use AdMob and Facebook SDKs, you must disclose that Google/Meta collects certain data:*

1. **Data Collection**: **Yes**.
2. **Encrypted in Transit**: **Yes**.
3. **Account Deletion**: **No** (as you have no traditional accounts).
4. **Data Types**:
   - **Location -> Approximate location**: Collected (Optional - used by AdMob for ads/analytics).
   - **Device or other IDs**: Collected (Required).
   - **App info and performance -> Crash logs & Diagnostics**: Collected.

#### Detailed Answers for "Device or other IDs":
When filling out the specific page for **Device or other IDs**, answer exactly like this:
- **Is this data collected, shared, or both?** -> **Collected**
- **Is this data processed ephemerally?** -> **No, this collected data is not processed ephemerally**
- **Is this data required for your app, or can users choose whether it's collected?** -> **Data collection is required**
  *(Note: Even with European GDPR consent dialogs, AdMob still collects base-level device data for invalid traffic detection, so "Required" is the standard safe answer to avoid Google Play rejections).*
- **Why is this user data collected?** (Select all that apply):
  - ✅ **Advertising or marketing** *(For displaying AdMob ads)*
  - ✅ **Analytics** *(For tracking app performance/usage)*
  - ✅ **Fraud prevention, security, and compliance** *(AdMob uses this to detect invalid ad clicks)*
- **Why is this user data shared?** (Leave blank unless you specifically checked "Shared" in the first question).

#### Detailed Answers for "Crash logs" (under App info and performance):
When filling out the specific page for **Crash logs**, answer exactly like this:
- **Is this data collected, shared, or both?** -> **Collected**
- **Is this data processed ephemerally?** -> **No, this collected data is not processed ephemerally**
- **Is this data required for your app, or can users choose whether it's collected?** -> **Data collection is required** *(SDKs like AdMob and Facebook collect diagnostic/crash data automatically when ad/login failures occur, which cannot be disabled by the user).*
- **Why is this user data collected?** (Select all that apply):
  - ✅ **Analytics** *(Meaning: "Used to collect data about how users use your app, or how your app performs. For example... to diagnose and fix bugs or crashes...")*
- **Why is this user data shared?** (Leave blank unless you checked "Shared" in the first step).

5. **Data Usage**: Select **Advertising or Marketing** and **Analytics**.

### 🏛️ Government Apps
- **Answer**: **No**.

---

## 2. Store Listing Details

### 🏷️ Category
- **Application Type**: **Game**.
- **Category**: **Puzzle**.

### 📧 Contact Details
- **Email**: `aacrazyenterprises@gmail.com`
- **Website**: `https://yourusername.github.io/your-repo-name/`

---

*Tip: Always double-check your GitHub URLs are live before submitting to Google for review!*
