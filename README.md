# Product Studio

Static product-photography website for GitHub Pages.

## Publish

GitHub Pages should use branch `main` and folder `/(root)`.

## AI connection

The website uses the official Pollinations Connect web component. Visitors connect their own Pollinations account through the provider's authorization screen; the website does not ask them to paste an API key. The component requests a one-day authorization with a suggested $1 spending cap. The visitor must review the consent screen and may change or reject the requested budget.

The temporary authorized credential is held in page memory and is not saved in localStorage or committed to this repository. Image editing calls `POST https://gen.pollinations.ai/v1/images/edits`.

AI usage may cost money and is not guaranteed to be free. Do not authorize spending without permission from a parent or guardian. Check the provider's current prices, model availability, and terms before use.

## Features

- Upload JPG, PNG, or WEBP (up to 12 MB)
- Four product-photo styles and an optional prompt
- AI image editing based on the uploaded product photo
- Result preview and download
- Responsive layout for phones and desktop

AI may alter small product details, labels, or logos. Review every result before publishing.
