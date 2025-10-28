# **Exoticca In-App NPS Survey Mock-up**

## **1\. Project Goal**

This project provides an interactive HTML mock-up designed to visualize a comprehensive, dynamic in-app Net Promoter Score (NPS) and post-trip feedback survey for Exoticca's mobile application.

The primary goal is to provide the tech team with a tangible, interactive prototype demonstrating the desired user interface (UI), user experience (UX), and complex conditional logic before actual development begins. It simulates the look and feel of the Exoticca app and includes advanced survey features.

## **2\. Files Included**

1. **nps-advanced-in-app.html**:  
   * The core interactive mock-up.  
   * A single, self-contained HTML file using vanilla JavaScript and Tailwind CSS.  
   * Simulates the mobile app environment and the multi-step survey modal.  
2. **NPS\_logic.html**  
   * A technical strategy document (Markdown).  
   * Outlines the backend logic, database structure (Firestore example), and multi-channel (App/Email) synchronization required for a production implementation.  
   * Includes a flowchart diagram (Mermaid syntax) illustrating the user journey and system interactions.  
3. **README.md** (This file):  
   * Provides an overview of the project, features, and usage instructions.

## **3\. Mock-up Features (nps-advanced-in-app.html)**

* **Exoticca Styling:** Mimics the app's visual design (colors, fonts, button styles).  
* **Modal Presentation:** Opens automatically on load, simulating an in-app survey trigger.  
* **Progress Bar:** Shows user's completion progress through the survey.  
* **NPS Score:** Uses an interactive 1-10 slider with dynamic descriptors.  
* **Component Ratings:** Dynamically generated 1-5 rating questions based on mock booking data.  
* **Conditional Logic:**  
  * Skips irrelevant questions (e.g., flights if is\_land\_only, advisor info if not B2B).  
  * Shows follow-up questions *only* for low component scores (1-3).  
  * Includes a dedicated Customer Service channel selection page that conditionally skips the CS rating question.  
* **Dynamic Hotel Rating:** Generates a list of hotels to rate based on mock booking data (scrollable if many hotels).  
* **Multi-Select Options:** Allows selecting multiple answers for follow-up, CS channels, and retention questions.  
* **"Other" Option with Text Input:** Provides a free-text field when "Other" is selected in multi-choice questions.  
* **Retention Question:** Asks what would increase the likelihood of booking again.  
* **Free-Text Feedback:** Final open-ended comment box.  
* **Navigation:** Robust "Next" and "Previous" button logic.  
* **Simulated AI Analysis (Gemini):** Includes a loading state and a mock dynamic "Thank You" message based on the overall feedback, simulating a call to the Gemini API.

## **4\. How to Use the Mock-up**

1. Save the nps-advanced-in-app.html file to your computer.  
2. Double-click the file. It will open in your default web browser.  
3. Interact with the survey as a user would.  
4. Open the browser's Developer Console (usually by pressing F12) to see the final surveyAnswers object logged when you submit, simulating the data payload sent to the backend.

