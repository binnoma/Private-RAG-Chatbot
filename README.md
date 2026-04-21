# 🤖 Private RAG Chatbot (المساعد الذكي الخصوصي)

![Project Preview](C:\Users\pch\.gemini\antigravity\brain\a9584eac-f021-4455-95a1-8cf355fb0aee\private_rag_chatbot_preview_v2_1776767013044.png)


[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python: 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Framework: LangChain](https://img.shields.io/badge/Framework-LangChain-green.svg)](https://www.langchain.com/)

مشروع مفتوح المصدر لبناء نظام **Retrieval-Augmented Generation (RAG)** محلي بالكامل، يركز على الخصوصية المطلقة والعمل دون اتصال بالإنترنت (Offline) للاستخدام المؤسسي والشخصي.

---

## 🌟 نظرة عامة
هدف هذا المشروع هو تمكين المستخدمين من الدردشة مع مستنداتهم الخاصة (PDF, TXT, DOCX) باستخدام نماذج لغوية ضخمة (LLMs) تعمل محلياً، مما يضمن عدم خروج أي بيانات حساسة خارج جهازك أو شبكة الشركة.

### 🚀 الميزات الرئيسية
- **خصوصية 100%**: لا يتم إرسال أي بيانات إلى سحابة خارجية.
- **دعم متعدد اللغات**: استخدام نموذج `multilingual-e5-large` للتعامل مع اللغة العربية والإنجليزية بكفاءة.
- **قاعدة بيانات شعاعية (Vector DB)**: استخدام ChromaDB لتخزين واسترجاع المعلومات بسرعة فائقة.
- **نماذج محلية**: التكامل مع Ollama لتشغيل Llama 3 أو أي نموذج آخر.
- **واجهة مستخدم حديثة**: واجهة تفاعلية سهلة الاستخدام (Gradio/Streamlit).

---

## 🛠 التقنيات المستخدمة
- **اللغة**: Python 3.10+
- **إطار العمل**: LangChain
- **النماذج المحلية**: Ollama (Llama 3)
- **التمثيل الشعاعي (Embeddings)**: HuggingFace (multilingual-e5-large)
- **قاعدة البيانات**: ChromaDB
- **معالجة الملفات**: PyMuPDF / Unstructured

---

## 📁 هيكلية المشروع
```text
.
├── data/               # المجلد المخصص لوضع المستندات المراد فهرستها
├── chroma_db/          # مكان تخزين قاعدة البيانات الشعاعية
├── src/                # الكود البرمجي للمشروع
│   ├── engine/         # منطق الـ RAG والربط مع النماذج
│   ├── ui/             # واجهة المستخدم
│   └── utils/          # أدوات مساعدة ومعالجة النصوص
├── requirements.txt    # المكتبات المطلوبة
└── README.md           # هذا الملف
```

---

## ⚙️ البدء في العمل
### 1. المتطلبات المسبقة
- تثبيت [Python 3.10+](https://www.python.org/downloads/)
- تثبيت [Ollama](https://ollama.ai/) وتشغيل نموذج Llama 3:
  ```bash
  ollama run llama3
  ```

### 2. التثبيت
```bash
git clone https://github.com/username/private-rag-chatbot.git
cd private-rag-chatbot
python -m venv venv
source venv/bin/activate  # لنظام ويندوز: venv\Scripts\activate
pip install -r requirements.txt
```

---

## 🤝 المساهمة (Contribution)
نحن نرحب بكل من يرغب في المساهمة في تطوير هذا المشروع! سواء كنت ترغب في تحسين الكود، إضافة ميزات جديدة، أو تحسين التوثيق.

يرجى مراجعة ملف [CONTRIBUTING.md](CONTRIBUTING.md) لمزيد من التفاصيل حول كيفية البدء.

---

## 🗺 خارطة الطريق (Roadmap)
- [ ] دعم ملفات Excel و CSV.
- [ ] إضافة نظام ذاكرة (Conversation Memory) متطور.
- [ ] دعم نماذج Vision (للدردشة مع الصور).
- [ ] واجهة مستخدم مبنية بـ Next.js لمزيد من الاحترافية.

---

---

## 📄 الترخيص
هذا المشروع مرخص بموجب رخصة MIT - راجع ملف [LICENSE](LICENSE) للتفاصيل.

---
<div align="center">
  <h3>صنع بحب من الإمارات 🇦🇪</h3>
  <p><b>المتصور: @binnoma</b></p>
</div>

