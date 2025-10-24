# Asset List Document Structure

An **Asset List** is a centralized document that tracks all the assets used in a game/animation project. It helps the team stay organized, ensures proper licensing, and clearly shows who is responsible for each asset. A well-maintained asset list typically includes:
- **Descriptive names** of all assets
- **File names** following naming conventions
- **Type, format, and origin** of each asset
- **Creator, license, and reference URLs**
- **Intended use** and **status**
- **Team member responsible** for managing the asset
- Optional fields like **version number, dependencies, approval status,** and **notes**

Maintaining an asset list is a professional standard in game development, ensuring that assets are easily identifiable, tracked, and properly credited.

---
# Example Asset List Document

## 🔊 Audio Assets

| Trash Collected - SFX  | Details |
|--------|---------|
| **Asset File Name** | SX_trash-collected.wav |
| **Asset Image** | N/A (audio asset) |
| **Asset Type** | Audio |
| **Format** | WAV |
| **Source / Origin** | Free |
| **Creator / Composer** | Axilirate |
| **URL / Reference** | [Free Sound](https://freesound.org/people/Axilirate/sounds/XXXXX/) |
| **License / Usage Rights** | CC0 1.0 |
| **Intended Use** | Played when the player collects a trash bag |
| **Status** | Final |
| **Team Member Responsible** | Stu Dent |
| **Date Added / Updated** | 2024-02-24 |
| **Version Number** | v1 |
| **Dependencies** | None |
| **Approval Status** | ✔️ Approved |
| **Notes** | Collection sound effect; no further modifications required |

| Scratching Metal - SFX | Details |
|--------|---------|
| **Asset File Name** | SX_scratchingMetal.mp3 |
| **Asset Image** | N/A (audio asset) |
| **Asset Type** | Audio |
| **Format** | WAV |
| **Source / Origin** | Free |
| **Creator / Composer** | floraphonic |
| **URL / Reference** | [Pixabay](https://pixabay.com/sound-effects/scratching-metal-4-188119/) |
| **License / Usage Rights** | [Pixabay Licensee](https://pixabay.com/service/license-summary)|
| **Intended Use** | Played metal park gate opens and closes |
| **Status** | Final |
| **Team Member Responsible** | Dent |
| **Date Added / Updated** | 2025-10-24 |
| **Version Number** | v1 |
| **Dependencies** | None |
| **Approval Status** | 👀 In Review |
| **Notes** | Collection sound effect; no further modifications required |

## Sprite Assets
| Trash Bin | Details |
|--------|---------|
| **Asset File Name** | SP_trash-bin.png |
| **Asset Image** | <img src="https://cdn.pixabay.com/photo/2016/03/31/20/37/garbage-1295900_1280.png" alt="Alt Text" width="64" height="auto">|
| **Asset Type** | Sprite|
| **Format** | PNG |
| **Source / Origin** | Free |
| **Creator / Composer** | Open Clipart-Vectors |
| **URL / Reference** | [Pixabay](https://pixabay.com/vectors/garbage-icon-rubbish-trash-1295900/) |
| **License / Usage Rights** | [Pixabay Licensee](https://pixabay.com/service/license-summary)|
| **Intended Use** | HUD icon representing collected trash, displayed alongside the counter |
| **Status** | Final |
| **Team Member Responsible** | Dent |
| **Date Added / Updated** | 2025-10-24 |
| **Version Number** | v1 |
| **Dependencies** | None |
| **Approval Status** | 👀 In Review |
| **Notes** | Collection sound effect; no further modifications required |

---

## Asset List Template

Use the structure below as a **template for organizing your Asset List**.


```
# 🗂️ Asset List

### **Asset Table**

| Name | Details |
|--------|-------------|
| **Asset File Name** | File name following the asset naming **naming conventions** |
| **Asset Image** | Thumbnail or screenshot of the asset (if applicable) |
| **Asset Type** | Art / Audio / Plugin / Package / Other |
| **Format** | File type (PNG, MP3, FBX, PSD, etc.) |
| **Source / Origin** | Created in-house, purchased, or free |
| **Creator / Composer** | Individual or company who created the asset |
| **URL / Reference** | Link to external asset or repository |
| **License / Usage Rights** | Commercial, personal, royalty-free, etc. |
| **Intended Use** | Level, UI, character, sound effect, background music, etc. |
| **Status** | Placeholder, in-progress, final |
| **Team Member Responsible** | Who owns or manages the asset in the project |
| **Date Added / Updated** | When the asset was first added or last updated |
| **Version Number** | Version of the asset for iterative updates (e.g., v1, v2) |
| **Dependencies** | Any dependencies, e.g., specific shader, plugin, or script |
| **Approval Status** | Reviewed or approved by art lead or director, if applicable |
| **Notes** | Any extra info (modifications, resolution, loopable, etc.) |
```

---