# Product Studio

A static, mobile-friendly product photography interface for GitHub Pages.

## Publish with GitHub Pages

1. Open the repository Settings.
2. Open **Pages** in the sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then Save.
5. Wait for the deployment to finish. The site URL will be:
   https://focusforglobal-code.github.io/product-ai-studio/

## AI generation

The UI uses the Pollinations image-edit endpoint:
`POST https://gen.pollinations.ai/v1/images/edits`

A visitor must supply their own Pollinations API key in **Настройки AI**. The key is held only in the current browser tab and is not stored in this repository. Do not put secret keys into HTML, JavaScript, GitHub Pages, or commit history.

API use may require balance and can incur charges. Free, unlimited image generation is not guaranteed. Check the provider's current model catalogue, pricing, and limits before using it.

## Current features

- Upload JPG, PNG, or WEBP (up to 12 MB)
- Four creative styles and an optional prompt
- Image-edit request using the uploaded photo as a reference
- Result preview and download
- Responsive layout for phones and desktop

## Important

AI editing can change small product details, labels, or logos. Review the output against the original before publishing a product listing.
