# BookCoverCreator
Its a smart book cover converter. Convert your normal photo cover of any book to professional catalog quality image.
Book Cover to Digital Catalog Converter
This automation tool is built with Google AI Studio and Gemini 1.5 Pro/2.0 Flash. It transforms photos of book covers into 2D digital assets for e-commerce.
📖 Overview
Manually editing book covers for an online bookstore can be time-consuming. This tool uses Multimodal AI to correct perspectives, remove backgrounds, and enhance multi-language (Bengali & Arabic) typography while maintaining the original print integrity.
✨ Key Features
Perspective Correction: Automatically flattens tilted or skewed photos.
Background Removal: Isolates the book cover on a clean, professional white background.
Multi-Language Preservation: Optimized for Bengali (বাংলা) and Arabic (عربي) scripts.
No Script Distortion: Prevents the AI from misinterpreting characters as Hindi/Devanagari.
Batch Processing: Handles multiple images in a single session.
🛠️ System Prompt
To achieve the best results in Google AI Studio, use the following system instruction:
markdown
Role: Digital Asset Specialist and Multi-Language OCR Optimizer.

Task: Process multiple uploaded images of book covers and transform each into a high-quality, professional 2D digital catalog asset.

Constraints:
1. Perspective: Align covers to a perfectly flat, frontal 2D plane.
2. Cleanup: Remove shadows, glares, and original backgrounds (#FFFFFF background).
3. Language: Preserve Bengali and Arabic text exactly.
4. STRICT: No conversion to Hindi/Devanagari script under any circumstances.
5. Quality: Sharpen text and enhance color vibrancy for e-commerce standards.
Use code with caution.
🚀 How to Use
Open Google AI Studio: Log in to google.com.
Select Model: Choose Gemini 1.5 Pro or Gemini 2.0 Flash.
Input System Instructions: Copy and paste the prompt provided above into the System Instructions block.
Upload Photos: Click the + icon to upload raw book cover photos.
Run: Click "Run" or "Generate" to receive the processed digital assets.
📌 Requirements
Google Cloud/AI Studio API Key (for developers).
Clear Input Images: Photos taken in natural light with minimal glare yield the best results, even though the AI corrects perspective.
