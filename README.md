# 🎨 PixelFlow: text-to-image with n8n

An **n8n** workflow that turns a text prompt into an image with **Stable Diffusion XL**, running on **Cloudflare Workers AI**.

![The n8n image generation workflow](Image%20generation%20workflow%20ss.png)

---

## ⚙️ How it works

| Node | What it does |
|---|---|
| **When clicking 'Execute workflow'** | Manual trigger that starts a run |
| **Edit Fields** | Holds the `prompt` text (the sample is "Monkey eating pizza") |
| **HTTP Request** | `POST`s `{"prompt": "..."}` to Cloudflare Workers AI's `@cf/stabilityai/stable-diffusion-xl-base-1.0` model with a Bearer token, and gets the generated image back |

The run returns the image as binary data in n8n, where you can preview it, download it or pass it to another node (for example to save it to Drive or post it somewhere).

A screen recording of a run is in `VID_20251213_202756.mp4`.

---

## 🔧 Setup

1. **Get Cloudflare credentials.** In the Cloudflare dashboard, copy your **Account ID** and create an **API token** with *Workers AI* permission.
2. **Import the workflow.** In n8n, choose **Import from file** and pick `Image Generation 1.json`.
3. **Add your credentials.** In the **HTTP Request** node, replace `YOUR_ACCOUNT_ID` in the URL. For the token, the safest way is an n8n **Header Auth** credential (`Authorization: Bearer <token>`) instead of typing it into the node, so it never ends up in an exported workflow.
4. **Set a prompt** in **Edit Fields**, then click **Execute workflow**.

---

## 📂 Files

```
Image Generation 1.json           the n8n workflow (credentials replaced with placeholders)
Image generation workflow ss.png  screenshot of the workflow
VID_20251213_202756.mp4           screen recording of a run
```

---

## 🛠 Tech Stack

- **n8n** (manual trigger, Set and HTTP Request nodes)
- **Cloudflare Workers AI**
- **Stable Diffusion XL** (`stable-diffusion-xl-base-1.0`)
- REST API with JSON payloads

---

## 🌟 Ideas for later

- A webhook or form trigger so anyone can send a prompt
- Negative prompts, image size and number of steps as inputs
- Saving each image with its prompt

---

## 👩‍💻 Author

**Parshvi Goyal** · [Portfolio](https://parshvigoyal.github.io/parshvi-portfolio/) · [GitHub](https://github.com/parshvigoyal)
