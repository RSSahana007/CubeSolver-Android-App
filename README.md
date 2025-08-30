# 📱 Cube Solver App

An Android application designed to process and solve cube-based puzzles with camera input and algorithmic solutions.  
This project demonstrates skills in **Android development, computer vision integration, and algorithmic problem-solving**.  

---

## 🚀 Features
- 📷 **Camera Integration** – Capture images of the cube using device camera.  
- 🔒 **Secure File Sharing** – Implemented with Android `FileProvider`.  
- 🧮 **Algorithmic Solver** – Logic for solving cube states using efficient algorithms (Kociemba integrated).  
- 💾 **Data Backup & Restore** – Supports Android Auto Backup and cloud data extraction rules.  
- 🌐 **Network Security Config** – Custom rules for secure API communication.  
- 🎨 **Modern UI** – Built with Material Design principles.  

---

## 📂 Project Structure
```plaintext
CubeSolver/
│── manifests/
│   └── AndroidManifest.xml
│
│── java/com/example/cubesolver/
│   ├── MainActivity.java              # Launcher activity
│   ├── AlgorithmSolutionActivity.java # Handles cube-solving logic
│   ├── SolutionActivity.java          # Displays solution
│   └── ImageUtils.java                # Utility functions for image processing
│
│── res/xml/
│   ├── backup_rules.xml
│   ├── data_extraction_rules.xml
│   ├── file_paths.xml
│   └── network_security_config.xml
│
└── README.md
```

---

## 🛠️ Tech Stack
- **Language**: Java (Android)  
- **IDE**: Android Studio  
- **Key Components**:  
  - AndroidX libraries  
  - Camera API  
  - FileProvider for secure storage  
  - Custom Network Security Config  
  - **Kociemba Algorithm** for Rubik’s Cube solving  

---

## 🧮 Algorithmic Solver (Kociemba Integration)

This app integrates the **Kociemba two-phase algorithm** to compute efficient Rubik’s Cube solutions.

### Example (Java):

```java
import com.cube.kociemba.Solver;

String scrambled = "DUUBUL..."; // 54-char cube state
String solution = Solver.solve(scrambled);

System.out.println("Solution: " + solution);
```

👉 This outputs a sequence of cube rotations (e.g., `R U R' U' F ...`) which the app then displays step-by-step in the **SolutionActivity**.

---

## ⚙️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/CubeSolver.git
   cd CubeSolver
   ```
2. Open in **Android Studio**.  
3. Sync Gradle dependencies.  
4. Run on an emulator or physical device (Camera permission required).  

---

## 🎯 Skills Highlighted
- Android App Development  
- Secure File Handling & Permissions  
- Data Backup & Cloud Extraction Rules  
- Algorithmic Problem Solving (Kociemba Algorithm)  
- Mobile UI/UX with Material Design  

---

## 📜 License
This project is for **educational and placement purposes** only.  

---

## 👨‍💻 Author
**Riddhi Sunder Sahana**
