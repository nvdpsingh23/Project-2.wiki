# Visionary Tales - Demonstration

## 1. Results for Different Pins
Below are separate screenshots showing the application's results for different Pinterest pins:

### 1.1 Pin 1: [Pin Description or Title]
#### Pin 1 Results
![Pin 1 Results](https://github.com/user-attachments/assets/965c08be-e7b7-46cd-b9c2-8f405de19598) 

### 1.2 Pin 2: [Pin Description or Title]
#### Pin 2 Results
![Pin 2 Results](https://github.com/user-attachments/assets/27b2d8c2-61fc-4f4c-8174-7711b8d4c71d)

### 1.3 Pin 3: [Pin Description or Title]
#### Pin 3 Results
![Pin 3 Results](https://github.com/user-attachments/assets/866f99d5-5ee4-4652-903f-f0425ff9405a)


## 2. Fetching and Analyzing User's Pinterest Pins
### 2.1 Screenshot of Fetching Pinterest Pins
Below is a screenshot showing how the application fetches the pins uploaded by the user from their Pinterest account:
![Fetching Pinterest Pins](https://github.com/user-attachments/assets/987a29af-18f6-4384-af64-3cec6171a917)

### 2.2 Resulting Change in Application Output
Once the pins are fetched, the Google Vision API processes them, and the story generation through Gemini is updated accordingly. Below is the updated output:

![Updated Output](https://github.com/user-attachments/assets/f820a073-7205-4768-aa8d-ced831b8da3f)


## 3. Stored Data in Google Database
### 3.1 Screenshot of Google Firestore Database
The following screenshot shows the data structure and stored information in the Google Firestore database after the user uploads new pins:

![Firestore Database](https://github.com/user-attachments/assets/ac4146af-ca9b-423a-8eec-f13008975543)



## 4. Application Use of Google Vision API and Gemini
### 4.1 API Call Details
Below is a screenshot demonstrating the API calls made by the application to the Google Vision API and Gemini for processing the uploaded Pinterest pins:

![API Calls](https://github.com/user-attachments/assets/22be5bfb-df07-4bc3-a521-56a723018c03)


### 4.2 Example of Returned Results
Here is an example of the results returned by the Google Vision API, showing how the image was analyzed:

![Vision API Results](https://github.com/user-attachments/assets/94002989-f0f1-48c1-93e5-0adec6a5c9ed)

## Conclusion
This demonstration provides a comprehensive overview of the **Visionary Tales** app's functionality:

- Results for different pins uploaded by the user are displayed.
- New pins uploaded by the user are dynamically processed and analyzed.
- Data is efficiently stored in Google Firestore.
- Google Vision API and Gemini are successfully integrated to analyze images and generate unique stories.