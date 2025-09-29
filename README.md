# Multimodal Outfit & Style Advisor

## Project Overview
The **Multimodal Outfit & Style Advisor** is an AI-powered fashion assistant that combines image and text inputs to provide personalized style recommendations. Users can upload an outfit image and provide a style prompt, and the agent returns outfit suggestions, accessories, and optional annotated visuals for a complete fashion look.

---

## Features
- **Multimodal Input:** Accepts both images and descriptive text prompts.
- **Style Recommendations:** Suggests footwear, bags, outerwear, and accessories tailored to the uploaded outfit.
- **Annotated Visuals:** Highlights outfit elements with bounding boxes and labels (optional).
- **Interactive Interface:** Web-based interface powered by Gradio for easy experimentation.
- **Customizable Prompts:** Users can tailor style prompts for different occasions or vibes (casual, party, work, etc.).

---

## Tech Stack
- **Python** – Core programming language  
- **Gradio** – Web-based interface for user interaction  
- **Pillow** – Image processing and annotation  
- **Groq Vision SDK** – Multimodal AI model processing (image + text)  

---

## Usage
1. Set up your environment and install dependencies:

```bash
pip install gradio Pillow requests
pip install groq_vision