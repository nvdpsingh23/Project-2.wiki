## Project Proposal: Visionary Tales Using Google Vision API

**Group 10**  
**Jathin Kalyanam (ql7229)**  
**Navdeep Singh (eh8100)**  
**Sree Vardhan Reddy Aerva (ie3497)**  


## Table of Contents
1. [Intro](./Intro)
2. [Description](./Description)
3. [Code](./Code)
4. [Demonstration](./Demonstration)
5. [Google Database Setup](./Google-Database-Setup)
6. [YouTube Video](./YouTube-Video)
7. [Analytics Report](./Analytics-Report)

---

### 1. Purpose of the Application
Visionary Tales is an interactive web application that transforms Pinterest API images into personalized digital narratives. By analyzing objects, scenes, and emotions in the images using the Google Vision API, the app creates captivating stories, enabling users to relive their experiences through visually-driven storytelling.

### 2. Overview of the Interface

#### User Input 
- **Functionality:** Users can login, which will be analyzed to generate unique stories.
- **Interface:** The user-friendly interface includes a login portal for their Pinterest, which will fetch images, using Pinterest API,

**Mockup Example:**
- Collecting Images Using Pinterest API.
![image](https://github.com/user-attachments/assets/c382c160-994a-40ce-a094-90564c5b0e3a)

<img width="1470" alt="Screenshot 2024-12-02 at 11 31 26 PM" src="https://github.com/user-attachments/assets/49f873a0-7197-409d-b41e-4a628272d7ae">

<img width="1470" alt="Screenshot 2024-12-02 at 11 30 09 PM" src="https://github.com/user-attachments/assets/1b00b0b7-a654-43b3-b5c5-d1da95456841">

![image](https://github.com/user-attachments/assets/c491a966-90cc-44b4-abb5-e77764e651f5)




#### Image Analysis and Data Generation
- **Process:** Once an image is fetched, the Google Vision API analyzes the content, identifying objects, emotions, and scenes.
- **Data Flow:** The API’s results (labels and metadata) are stored in the backend database and linked to narrative elements.
- **Database Interaction:** The analysis results (labels, metadata) are saved and associated with the user's profile for easy future retrieval.


#### Story Generation (Generated Output)
- **Functionality:** Based on the API analysis, the system creates personalized stories that incorporate the fetched image.
- **Interface:** Users can view the generated stories along with the corresponding images and have options to edit, save, or share the story.

### 3. Storage and Retrieval of Data

#### Data Storage
- The image labels and generated stories are stored in a relational database, linked to the user’s profile for future access.

#### Retrieval and Interaction
- Users can revisit their profiles to view or manage previously generated stories and images. The dashboard provides options to interact with saved stories.
![image](https://github.com/user-attachments/assets/1071c143-7e9d-4d6d-b17f-71704649ba1f)
![image](https://github.com/user-attachments/assets/e2fd4b1c-ad55-4921-954f-88a2ceff1676)
![image](https://github.com/user-attachments/assets/5eeddeb4-c5f4-41ae-9bb0-13ab5b4493ae)



### 4. Output of the Application
<img width="1470" alt="Screenshot 2024-12-02 at 11 31 45 PM" src="https://github.com/user-attachments/assets/bd8ceb09-c2ea-43be-9a64-745ba494f106">



#### Primary Output
- A personalized narrative based on the image content analyzed by the Google Vision API.

#### Additional Features
- "Save for Later" option to revisit the story.
- "View/Edit Story" button to modify the generated narrative.
- User dashboard to easily access past stories and images.

### 5. Database Structure (Backend)

#### Key Tables:
1. **Users:**
   - Stores user details like user ID and name.

2. **Image Analysis Results:**
   - Stores the labels returned by the Google Vision API for each uploaded image.

3. **Generated Stories:**
   - Stores the created narratives and associated metadata.

4. **Saved Stories:**
   - Stores user-selected stories for future reference.

#### Data Flow:
![image](https://github.com/user-attachments/assets/3cb50716-49d6-4a3e-ab58-b92eb7aaf4c7)


1. Image is fetched from Pinterest → Image sent to Google Vision API for analysis.
2. Image labels are stored in the **Image Analysis Results** table.
3. Generated stories are created and stored in the **Generated Stories** table.
4. Users save stories, and they are stored in the **Saved Stories** table linked to their profiles.

### Conclusion
Visionary Tales offers a unique storytelling experience by integrating advanced image analysis with creative narrative generation. The intuitive design and seamless interaction with Google's Vision API allow users to explore their memories in a novel, engaging way, while also providing the option to edit, save, and share their stories.