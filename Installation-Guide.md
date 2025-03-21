## 🛠️ Installation  

### **🔹 Prerequisites**  
- A modern web browser (Chrome, Firefox, Edge)  
- An API key from **[API Ninjas Quotes API](https://www.api-ninjas.com/api/quotes)**  
- [Node.js](https://nodejs.org/en) and [npm](https://www.npmjs.com/)  
- Python 3 and pip  

---

### **🔹 Setup Steps**  

#### **1️⃣ Clone the repository**  
```bash
git clone https://github.com/hvpham-yorku/project-eecs3311-quote-wall.git
cd project-eecs3311-quote-wall
```

#### **2️⃣Navigate to the backend folder and enter the command below to download all required dependencies**
```bash
pip install -r requirements.txt
```

#### **3️⃣Check Node.js and npm installation**
```bash
node -v   # Check Node.js version  
npm -v    # Check npm version  
```

If you don't have Node.js installed, download it from https://nodejs.org/en.
To install dependencies, run:
```bash
npm install
```

#### **4️⃣ Start the backend server**
```bash
flask --app app run
```

#### **5️⃣ Navigate to the frontend folder and start the development server**
```bash
npm run dev
```