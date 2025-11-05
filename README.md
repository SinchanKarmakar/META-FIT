# 🧘 META-FIT: AI-Powered Exercise and Yoga Tracker

**META-FIT** is an intelligent fitness and yoga tracking web application that uses **computer vision** and **machine learning** to recognize, classify, and analyze yoga poses in real-time.  
The system helps users improve posture accuracy, avoid injuries, and make their fitness journey more personalized, efficient, and engaging.

---

## 🌟 Project Overview

**META-FIT** bridges the gap between traditional yoga instruction and modern AI-powered self-learning.  
By detecting human body keypoints and analyzing postures, it provides instant feedback on yoga poses — helping users correct errors and achieve optimal alignment during practice.

### 🎯 Goal
To make yoga and fitness more accessible, interactive, and safe for everyone through real-time posture detection and AI-based feedback.

---

## 🚀 Key Features

- 🧍‍♀️ **Pose Detection:** Detects and classifies yoga poses using computer vision (OpenPose / PoseNet-based approach).
- 🎥 **Real-Time Feedback:** Analyzes user posture live via webcam or uploaded images.
- 🧩 **AI-Powered Classification:** Employs deep learning (CNN & LSTM models) for accurate yoga pose recognition.
- 📊 **Progress Tracking:** Tracks duration and accuracy of each pose to visualize improvements over time.
- 👤 **Personalized Profiles:** Allows users to set goals, preferences, and health conditions for customized workouts.
- 💡 **Educational Insights:** Provides information about yoga pose benefits and correct techniques.
- 💾 **Offline Access:** Supports offline mode for exercises without internet connectivity.
- 🖥️ **Cross-Platform Design:** Compatible with web, Android, and iOS environments.

---

## 🧠 Technologies Used

| Category           | Tools & Libraries                                                                 |
|--------------------|-----------------------------------------------------------------------------------|
| **Frontend**       | HTML5, CSS3, JavaScript, Bootstrap                                                |
| **Backend**        | Flask (Python)                                                                   |
| **Machine Learning** | TensorFlow / Keras, OpenCV, Matplotlib                                           |
| **Database**       | SQLite                                                                           |
| **Dataset**        | [Yoga Pose Classification (Kaggle)](https://www.kaggle.com/elysian01/yoga-pose-classification) |

---

## ⚙️ System Architecture

### **1. Dataset Creation**
- Converts and preprocesses images (resizing, noise removal, contrast enhancement).
- Annotates body keypoints for pose training.
- Uses data augmentation for diverse representation.

### **2. Pose Detection**
- Employs pose estimation models like **OpenPose** or **PoseNet**.
- Detects and maps key body joints in real-time.
- Evaluates joint alignment and pose accuracy.

### **3. Image Classification**
- Trains CNN-based models to recognize yoga poses.
- Integrates backend prediction system.
- Displays classification results with Matplotlib and Flask web interface.

---

## 🧩 Working Mechanism

1. User uploads an image or activates the webcam.  
2. The system detects body keypoints and estimates pose angles.  
3. The AI model classifies the yoga pose (e.g., Tree Pose, Warrior Pose, Mountain Pose).  
4. The app provides immediate feedback and stores user performance history.

---

## 📈 Advantages

- ✅ Easy-to-use and visually appealing interface  
- ✅ Real-time posture correction and feedback  
- ✅ High pose detection accuracy (~99.58% on testing dataset)  
- ✅ Low computational complexity  
- ✅ Helps prevent injuries and ensures correct form  

---

## 🧩 System Diagrams (Conceptual)

- **ER Diagram:** Represents data relationships among user profiles, sessions, and pose data.  
- **Sequence Diagram:** Illustrates user interaction with the system for pose detection and feedback.  

---

## 🧪 Experimental Results

The model achieved:
- **Training Accuracy:** 99.58%  
- **Test Accuracy:** 99.58%  
- Robust pose detection for major yoga stances:
  - Tree Pose 🌳  
  - Warrior Pose 🛡️  
  - Downward Dog Pose 🐕  
  - Mountain Pose ⛰️  
  - Goddess Pose 🙏  

---

## 🔮 Future Scope

- Integration with **mobile devices** for real-time posture analysis.  
- Development of **AI-driven virtual yoga instructors**.  
- Personalized fitness insights based on user performance analytics.  
- Expansion of dataset for additional poses and multi-person detection.  
- Adaptation for **sports activity monitoring** and **rehabilitation therapy**.

---

## 🧑‍💻 Author

**👨‍🎓 Sinchan Karmakar**  
Department of CSE (IoT, Cybersecurity & Blockchain Technology)  
Institute of Engineering and Management, Kolkata  
**Project Guide:** Prof. Swagatam Basu  

---

## 📚 References

1. [JETIR Research Journal - Yoga Pose Detection](https://www.jetir.org/papers/JETIR2106072.pdf)  
2. [AIP Conference Proceedings](https://pubs.aip.org/aip/acp/article-pdf/18209037/020010_1_5.0183411.pdf)  
3. [Yoga Pose Classification Dataset - Kaggle](https://www.kaggle.com/elysian01/yoga-pose-classification)  
4. [TensorFlow Lite Pose Classification Tutorial](https://www.tensorflow.org/lite/tutorials/pose_classification)  
5. [Hindawi - Computational Intelligence and Neuroscience](https://www.hindawi.com/journals/cin/2022/4311350/)  

---

## 🧘 Conclusion

**META-FIT** successfully combines deep learning, computer vision, and health awareness to create an AI-powered yoga assistant that promotes correct posture, enhances self-learning, and minimizes injury risks.  
It marks a step toward smarter, more mindful, and personalized digital fitness experiences.

---

### ⭐ If you like this project, consider giving it a star on GitHub!
