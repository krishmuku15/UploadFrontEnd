# File Upload & Management Frontend

This is the **Vue.js** frontend for the File Upload & Management system.  
It allows users to:
- Upload image and video files
- View a list of uploaded files
- Edit file names via popup modal
- Restrict uploads to images & videos only

---

## 📦 Tech Stack
- **Vue 3**
- **Vite**
- **Axios**
- **Tailwind CSS** (optional styling)
- **JavaScript**

---

## ⚙️ Project Structure
```
src/
 ├── App.vue        # Main component
 ├── components/    # UI components
 ├── assets/        # Static assets
 ├── main.js        # App entry point
```

---

## 🚀 Setup & Run

### **1️ Prerequisites**
- Install **Node.js 18+**
- Install **npm** or **yarn**

---

### **2 Install Dependencies**
```bash
npm install
```
or
```bash
yarn install
```

---

### **3 Configure Backend API URL**
Edit `src/App.vue` or create `.env` file:
```env
VITE_API_BASE_URL=http://localhost:8080
```

Update Axios calls in your Vue components to use:
```js
axios.get(`${import.meta.env.VITE_API_BASE_URL}/files`)
```

---

### **4 Run Development Server**
```bash
npm run dev
```
Frontend will run at:
```
http://localhost:5173
```

---

### **5 Build for Production**
```bash
npm run build
```
The build output will be in the `dist/` folder.

---

## 🔌 API Integration

### Upload File
```js
const formData = new FormData();
formData.append('file', selectedFile);
await axios.post(`${API_BASE_URL}/files/upload`, formData, {
  headers: { 'Content-Type': 'multipart/form-data' }
});
```

### Fetch All Files
```js
const res = await axios.get(`${API_BASE_URL}/files`);
files.value = res.data;
```

### Rename File
```js
await axios.put(`${API_BASE_URL}/files/${fileId}`, null, {
  params: { newFileName }
});
```

---

## 📤 Deploy

### **Serve via Spring Boot**
1. Build frontend:
   ```bash
   npm run build
   ```
2. Copy the `dist/` folder contents into Spring Boot `src/main/resources/static/`.
3. Rebuild and run Spring Boot backend.

---

## 🛠 Development Notes
- File upload restricted to **image** and **video** formats.
- Filename editing done via **popup modal**.
- Works with backend running at **http://localhost:8080**.

---
