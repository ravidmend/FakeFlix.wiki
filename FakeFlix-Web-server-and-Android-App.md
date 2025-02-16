# FakeFlix Wiki

## 📌 Getting Started

### **1️⃣ Run the Web Server and Android App**

Follow the steps in the [README](README.md) to start the backend and Android app.

After running `docker-compose`, open your web browser and navigate to:

```
http://localhost:X/
```

---

## 🎬 **User Registration & Login**

### **Register a New User**
1. Click on **Register**:
   ![Register](https://github.com/user-attachments/assets/282876a2-4969-434f-821a-289e14ebd374)

2. Fill in the required fields:
   - Use a valid **@gmail.com** email.
   - Password must be at least **8 characters long**.
   ![Fill details](https://github.com/user-attachments/assets/eb054c36-cc13-402c-946c-3cf916022d85)

3. Click **Register**.

---

### **Grant Admin Access**
1. Open **MongoDB**.
2. Locate the newly registered user and change the `isAdmin` field to `true`:
   ![Set Admin](https://github.com/user-attachments/assets/19510e7a-3ff1-4db4-b4f1-55851ab51290)

3. Refresh the web page and click on the **Admin** button in the top menu:
   ![Admin Panel](https://github.com/user-attachments/assets/a93f44a2-c55e-445c-9946-0c36343391ae)

---

## 🎥 **Managing Categories & Movies**

### **Add a New Category**
1. Enter a **category name** and **description**.
2. Click **Add Category**:
   ![Add Category](https://github.com/user-attachments/assets/dc897e74-5c38-46af-baa7-1fa4277fc6b5)

### **Add a New Movie**
1. Fill in the required fields.
   - **Thumbnail**: Choose an image file.
   - **Video**: Select a video file.
   - **Length**: Enter duration in **minutes**.
   ![Add Movie](https://github.com/user-attachments/assets/e4a8e43e-fb4e-47c7-9fbc-e6fc0bfa817b)

2. Click **Add Movie**.

### **Edit an Existing Movie**
1. Get the **movie ID** from MongoDB.
2. Search for the movie using its ID.
3. Edit the details and save changes.
   ![Edit Movie](https://github.com/user-attachments/assets/21de4974-03c4-403d-9b2a-d54b5b1e2ab6)

---

## 🎬 **Watching Movies & Using the Web App**

### **Browsing & Playing Movies**
1. The **top movie** plays automatically.
2. Click **Play** to watch.
   ![Homepage](https://github.com/user-attachments/assets/dd3bd9ef-56c8-4201-99cf-68172d6d5a3f)
3. Scroll to browse more movies.
   ![Browse Movies](https://github.com/user-attachments/assets/b75e2fd4-1530-4bdc-8064-0ccf36b9cc06)

### **Viewing Movie Details**
- Hover over a movie and click **More Info**.
- Click **Play** to start watching.
  ![Movie Description](https://github.com/user-attachments/assets/51998d6a-742c-450d-a430-373aae9b1a29)

### **Searching Movies**
1. Click on the **Search Icon**.
2. Enter a query to find movies.
   - Example (Light Theme):  
     ![Search](https://github.com/user-attachments/assets/17209725-cd2c-4c7a-b24d-f3be6350d4bf)
   - Example (Dark Theme):  
     ![Dark Theme](https://github.com/user-attachments/assets/95d57ed4-4e7f-4388-8376-40782b9eb580)

### **Switching Themes**
- Click the **Dark/Light Mode** button in the top menu.
  ![Theme Switch](https://github.com/user-attachments/assets/df2e08ba-1e36-471d-915f-7b8c1ddc8b84)

---

### **Login In And Recommendation System**
- Log Out and than click on log in

![13_login](https://github.com/user-attachments/assets/e555ab9b-db80-4926-bb0b-32b550327a8f)

- When trying to watch a movie you will get recommendations:

![Recommendations](https://github.com/user-attachments/assets/5fa2c8cb-1af1-4468-a042-5b19c3d49ff4)


## 📱 **Android App Usage**

### **Login as Admin**
1. Open the **Android App**.
2. Enter admin credentials.
   ![Login](https://github.com/user-attachments/assets/6439ce39-ef0c-4f61-ab00-33ff2da2ff0f)

### **Home Page**
- Displays available movies.
  ![Android Home](https://github.com/user-attachments/assets/5b9d8e03-1eab-4be8-a27a-2015bb3bc2a5)

### **Admin Panel**
- Click on the menu icon to access admin settings.
  ![Admin Menu](https://github.com/user-attachments/assets/c73c1075-c7b1-4f94-8be5-d8e5b28cef49)
- Add movies/categories similar to the web app.

### **Search by Movie ID**
1. Enter **MongoDB Movie ID**.
2. If correct, the movie details appear.
   ![Search Movie](https://github.com/user-attachments/assets/281e3257-c5ed-4559-ad6d-42d49551fc80)

### **Adding A Movie**
1. Click on Add Movie
2. Put the necesery fields (Put in notice you cant create a movie in an emulator, since you need an image and a video from the gallery)

![image](https://github.com/user-attachments/assets/a6264491-286a-46a3-afcc-0809905861fa)

### **Switch Themes**
- Use the **Toggle Theme** button in the side menu.
  ![Toggle Theme](https://github.com/user-attachments/assets/fdb5fb9f-0aaf-4467-9ec7-2667fa6b055e)

### **Browse by Category**
- Only categories with movies appear.
  ![Categories](https://github.com/user-attachments/assets/bdf620ad-faea-47ed-a381-9ca5ddc8c9cc)

### **Watching a Movie**
- Click **Watch Now** in the description page.
  ![Watch Now](https://github.com/user-attachments/assets/ffca31ea-a4bb-4664-9c8a-a14d2df73241)

### **Search Movies**
1. Click the **Search Icon**.
2. Enter your query.
  ![Android Search](https://github.com/user-attachments/assets/3b174416-375b-4f87-91fe-db2b5a640d67)

### **Registering a New User**
- Click **Log Out**, then **Get Started**.
- Fill in the fields (Use a **@gmail.com** email & 8+ character password).
  ![Register Android](https://github.com/user-attachments/assets/48847aeb-95b8-4c18-ae36-0baf18e60cc7)

### **Testing the Recommendation System**
- After watching some movies, click **Find Similar Movies** to see recommendations.

  ![image](https://github.com/user-attachments/assets/67aea9ab-a190-4696-8261-f7e84f84e10b)

---

## 🎉 **Enjoy Streaming on FakeFlix!**

