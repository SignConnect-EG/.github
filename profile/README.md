<p align="center">
  <a href="https://signconnect.digital">
    <img src="/assets/banner.png" alt="SignConnect: Every sign has a voice. Smart glove + AI for Arabic Sign Language translation." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://signconnect.digital"><img src="https://img.shields.io/badge/Website-signconnect.digital-4A6FA5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://play.google.com/store/apps/details?id=com.signconnect.glove"><img src="https://img.shields.io/badge/Google_Play-Get_the_app-56C596?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get it on Google Play"></a>
  <a href="https://wiki.signconnect.digital"><img src="https://img.shields.io/badge/Wiki-Docs_&_research-3A5A8C?style=for-the-badge&logo=bookstack&logoColor=white" alt="Wiki"></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/company/signconnect-eg/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.instagram.com/signconnect.eg/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=flat&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://www.facebook.com/SignConnect.eg"><img src="https://img.shields.io/badge/Facebook-1877F2?style=flat&logo=facebook&logoColor=white" alt="Facebook"></a>
  <a href="mailto:info@signconnect.digital"><img src="https://img.shields.io/badge/Email-info@signconnect.digital-555?style=flat&logo=maildotru&logoColor=white" alt="Email"></a>
</p>

---

## 👋 What is SignConnect?

For Deaf and hard-of-hearing people in the Arab world, everyday communication at a hospital, a government office, a classroom or a shop is still a daily barrier. **SignConnect** is a hardware + software system that **translates Arabic Sign Language into Arabic text and speech in real time**, so both sides can understand each other without an interpreter and without the hearing person knowing sign language.

> 🇪🇬 **بالعربي:** SignConnect نظام ذكي يترجم لغة الإشارة العربية إلى نص وصوت عربي في الوقت الحقيقي، باستخدام قفاز ذكي وتطبيق موبايل وذكاء اصطناعي، لتسهيل التواصل بين الصم وضعاف السمع والمجتمع من حولهم.

## ⚙️ How it works

| | Part | What it does |
| :---: | :--- | :--- |
| 🧤 | **Smart glove** | Flex sensors, an accelerometer and a gyroscope capture finger bending and hand movement. |
| 📱 | **Mobile app** | Receives the glove data over Bluetooth, recognises the sign with AI, and shows **Arabic text + speech**. [Get it on Google Play](https://play.google.com/store/apps/details?id=com.signconnect.glove). |
| 🧍 | **3D avatar** | Demonstrates each sign so users can learn it and check the correct hand position. |
| 📷 | **Camera AI** | A research track that recognises the Arabic Sign Language alphabet from a normal webcam, with no glove needed. |

**Wear & sign → the app recognises the gesture → Arabic text and speech, with the avatar showing the sign.**

## 🌟 Featured: ArSL-CNN

<a href="https://github.com/SignConnect-EG/ArSL-CNN"><img src="https://raw.githubusercontent.com/SignConnect-EG/ArSL-CNN/main/docs/v4-gradcam.jpg" alt="ArSL-CNN: the model focuses on the hand" width="100%"></a>

**[ArSL-CNN](https://github.com/SignConnect-EG/ArSL-CNN)** recognises the **32 letters of the Arabic Sign Language alphabet** from a webcam. It reaches **90.02% accuracy on 15 people the model never saw during training**. The repository keeps all four versions we built, from hand landmarks to ResNet-18 transfer learning, with real measured results and the lessons learned.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SignConnect-EG/ArSL-CNN/blob/main/notebooks/ArSL_CNN_Demo.ipynb)
&nbsp;[📖 Read the full story](https://wiki.signconnect.digital/?page=arsl-cnn-arabic-sign-language-recognition)
&nbsp;·&nbsp;[⬇️ Trained models](https://github.com/SignConnect-EG/ArSL-CNN/releases/latest)

## 📂 Public repositories

**Our work**

| Repository | Description |
| :--- | :--- |
| [**ArSL-CNN**](https://github.com/SignConnect-EG/ArSL-CNN) | Arabic Sign Language alphabet recognition from a webcam (PyTorch, 90.02%). Colab demo, trained models, English & Arabic docs. |

**References we studied** (forks of open-source projects that shaped our design; all credit to their original authors)

| Repository | Original | Why it matters to us |
| :--- | :--- | :--- |
| [Smart-Sign-Language-Translator-Glove](https://github.com/SignConnect-EG/Smart-Sign-Language-Translator-Glove) | [Gill003](https://github.com/Gill003/Smart-Sign-Language-Translator-Glove) | ESP32 glove with flex sensors + MPU-6050. [Our analysis on the wiki](https://wiki.signconnect.digital/?page=sign-language-translator-glove-reference). |
| [Smart-Glove-Sign-Language-Translator](https://github.com/SignConnect-EG/Smart-Glove-Sign-Language-Translator) | [WaniaKhance](https://github.com/WaniaKhance/Smart-Glove-Sign-Language-Translator) | Glove-to-speech with classic ML models compared. |
| [OCR_Egyptian_ID](https://github.com/SignConnect-EG/OCR_Egyptian_ID) | [NASO7Y](https://github.com/NASO7Y/OCR_Egyptian_ID) | Egyptian ID card reading with YOLO + EasyOCR. |
| [egypt-governorates-and-cities-db](https://github.com/SignConnect-EG/egypt-governorates-and-cities-db) | [Tech-Labs](https://github.com/Tech-Labs/egypt-governorates-and-cities-db) | Egyptian governorates and cities data. |
| [egypt-cities](https://github.com/SignConnect-EG/egypt-cities) | [mo7amed-said-223](https://github.com/mo7amed-said-223/egypt-cities) | Arabic/English administrative divisions of Egypt (JSON, SQL). |

## 🤝 How you can help

- ✋ **Record signs for our dataset.** Data is the biggest gap in Arabic Sign Language research. Add your signs on the [Data Collection Portal](https://signconnect.digital/Data-Collection-Portal/).
- 📝 **Share your experience** in our [public awareness survey](https://signconnect.digital/survey/Public-Awareness-Survey.html), or the [survey for healthcare professionals](https://signconnect.digital/survey/Healthcare-Professionals-Experiences.html).
- 🧪 **Try the camera model** in the [Colab demo](https://colab.research.google.com/github/SignConnect-EG/ArSL-CNN/blob/main/notebooks/ArSL_CNN_Demo.ipynb) and [open an issue](https://github.com/SignConnect-EG/ArSL-CNN/issues) with what you find.
- 🎓 **Students & researchers:** our code is MIT-licensed. Build on it, and write to us if you want to collaborate.

## 🌍 Where it helps

🏥 Hospitals & clinics · 🎓 Schools & universities · 🏛 Government services · 🚓 Emergency services · 🏢 Workplaces · 🛒 Everyday life

SignConnect supports the UN Sustainable Development Goals **SDG 4** (Quality Education), **SDG 10** (Reduced Inequalities) and **SDG 17** (Partnerships), and **Egypt Vision 2030**.

## 👥 Team

Graduation project, **Faculty of Computers & Information Sciences, Mansoura University**, Egypt.

**Supervision**

| Name | Role |
| :--- | :--- |
| Dr. Heba Kandil | Faculty Advisor & Supervisor |
| [Eng. Saher Walid](https://www.linkedin.com/in/saher-waleed-b113191b7/) | Technical Supervisor |

**Development team**

| Name | Role |
| :--- | :--- |
| [Amr Bedir Taher](https://www.linkedin.com/in/amrbedir/) | Back-end Developer, Aspiring Leader |
| [Karoline Rushdy Makary](https://www.linkedin.com/in/karoline-roshdy/) | Business Developer |
| [Karim Abdelaziz Eldreny](https://www.linkedin.com/in/xkarimabdelaziz/) | Embedded Engineer |
| [Kareem Mohamed Gomaa](https://www.linkedin.com/in/kareemmohamedgomaa/) | Flutter Developer |
| [Maged Ashraf Mohamed](https://www.linkedin.com/in/maged-ashraf73) | Back-end Developer |
| [Sandy Elfishy](https://www.linkedin.com/in/sandyelfishy) | Cyber Security Engineer |
| [Rahma Hatem Fouad](https://www.linkedin.com/in/rahma-hatem-76388a2a0) | UI/UX Designer |
| [Madonna Ebrahim Wahba](https://www.linkedin.com/in/madonnaebrahim/) | UI/UX Designer |
| [Christine Amir Sabry](https://www.linkedin.com/in/christineamir/) | Blender 3D Artist |
| [Karim Abdellatif Agoor](https://linkedin.com/in/kareem-agoor-254b98271) | Blender 3D Modeler |

## 📬 Contact

📧 **[info@signconnect.digital](mailto:info@signconnect.digital)** · 🌐 [signconnect.digital](https://signconnect.digital) · 📚 [wiki.signconnect.digital](https://wiki.signconnect.digital) · 🔗 [All our links](https://bio.signconnect.digital)

> **Empowering communication. Enabling inclusion. Connecting society.**

<p align="center">
  <a href="https://bio.signconnect.digital" target="_blank">
    <img src="/assets/bio-qrcode.svg" width="180px" alt="Share SignConnect"/>
  </a>
</p>

<p align="center">
  <img src="/assets/github-contribution-grid-snake.svg"/>
</p>
