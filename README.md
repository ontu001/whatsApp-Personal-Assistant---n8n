# WhatsApp AI Personal Assistant 🤖

## Truly Intelligent Multimodal Assistant for WhatsApp

This project introduces a sophisticated, multimodal AI assistant designed to operate directly within WhatsApp. It goes beyond standard chatbots, leveraging the power of **Google Gemini**, **AI Agents**, and a robust **Simple Memory** system to seamlessly analyze and respond intelligently to **images**, **audio**, **video**, and **text**. The result is a truly stateful and human-like personal assistant experience.

---

### **Visual Demonstration**

![WhatsApp AI Assistant in Action](https://github.com/ontu001/whatsApp-Personal-Assistant---n8n/blob/main/whatsapp_ai_assistnat.PNG)

---

## ✨ Key Capabilities and Features

The assistant is built for comprehensive versatility, providing deep contextual understanding across all media formats exchanged via WhatsApp.

| Capability | Description | Core Function |
| :--- | :--- | :--- |
| **📸 Image Analysis** | Upload any picture, and the assistant processes the content to provide **detailed descriptions, insights, and context-based analysis**. It can identify objects, explain scenes, or answer questions based on the visual input. | Multimodal Input Processing |
| **🎤 Audio Analysis** | Send a voice message or audio clip. The system automatically **transcribes the audio, understands the intent, and replies contextually**, enabling efficient hands-free interaction. | Transcription & NLU |
| **🎬 Video Analysis** | Share a video. The assistant **downloads the media, extracts key insights, and generates a concise summary** of the main events or topics within the video content. | Media Download & Summary Extraction |
| **💬 Text Interaction** | Engages in natural, real-time conversations. It analyzes text messages and leverages its memory to **retain full conversation history** for coherent and relevant responses. | Real-Time NLU & Chat |

---

## ⚙️ Technology & Architecture

The system's intelligence and reliability are powered by a modern, integrated stack:

* **Core Intelligence:** **Google Gemini Chat Model** provides state-of-the-art conversational abilities and multimodal understanding for analyzing diverse media inputs.
* **Workflow Automation:** Utilizes **AI Agents** (and platforms like n8n) to manage complex, multi-step tasks such as media downloading, external processing, and structured response generation.
* **Context Retention:** A **Simple Memory** mechanism ensures the assistant retains and utilizes conversation history (context) across different media inputs, providing a seamless, stateful interaction experience.

---

## 🚀 Getting Started

This guide outlines the high-level steps required to deploy and run the assistant on your own environment.

### Prerequisites
* A WhatsApp Business API account (or a service provider like Twilio, 360dialog, etc.).
* A **Google Gemini API Key** (`GEMINI_API_KEY`).
* A deployment environment for the core workflow (e.g., n8n).

### Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/ontu001/whatsApp-Personal-Assistant---n8n.git](https://github.com/ontu001/whatsApp-Personal-Assistant---n8n.git)
    cd whatsApp-Personal-Assistant---n8n
    ```
2.  **Configuration:**
    Configure your environment variables with the necessary API keys and WhatsApp credentials.
    ```
    # Example .env variables
    GEMINI_API_KEY=YOUR_GEMINI_API_KEY
    WHATSAPP_API_TOKEN=YOUR_WHATSAPP_TOKEN
    # ... other variables
    ```
3.  **Deployment:**
    Import and deploy the provided workflow (if applicable) into your chosen automation platform. Configure the WhatsApp Webhook to point to your deployed endpoint.

---

## 💡 Usage

Once deployed, simply interact with your WhatsApp number:

1.  **Text:** Send a question or command.
2.  **Image:** Send a photo and ask a question about it.
3.  **Voice Message:** Send a voice note for transcription and a contextual response.
4.  **Video:** Share a video link or file for a summarized analysis.

---

## 🤝 Contributing

Contributions are welcome! If you have suggestions or want to improve the codebase, please open an issue or submit a pull request.

---

## 📄 License

This project is open-sourced under the [MIT License](https://opensource.org/licenses/MIT).
