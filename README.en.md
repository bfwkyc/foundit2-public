# FoundIt2 – Find Animals by Photo

Upload one photo, and this web app finds animals that look similar among public lost-and-found animal notices.

This repository is **descriptive only**. It does not contain the code, which is managed privately.

## Stack

| Area | Used |
|---|---|
| Backend | Python, Flask |
| Frontend | React, MUI, React Router |
| Image embedding | SigLIP 2 (`google/siglip2-so400m-patch16-384`, Apache-2.0, [model card](https://huggingface.co/google/siglip2-so400m-patch16-384)) |
| Data and search | Supabase (PostgreSQL + pgvector) |
| Data source | Public API for lost animal search by the Ministry of Agriculture, Food and Rural Affairs (Korea) |

## Main features

- **Upload a photo**: The AI suggests the animal type, and the search runs after you confirm.
- **Breed candidates**: For dogs and cats, the app shows similar breed candidates.
- **Find similar animals**: Computes vector similarity with notice photos and sorts by similarity.
- **Rotate sideways photos upright**: Uses the rotation information in the photo before creating the vector.
- **Status display**: Shows each notice's protection status as text on its card.

## Documentation

Design records and research notes are not in this repository. They are managed in a separate private repository.

## License

- This repository does not contain code. The notice below applies to the project code.
- The project code is licensed under the PolyForm Strict License 1.0.0. The full text is available at https://polyformproject.org/licenses/strict/1.0.0 .
- Summary: You may use this code only for purposes the license permits (for example, personal use or non-commercial purposes). Distributing this code, modifying it, or creating derivative works based on it is not permitted. The exact scope follows the original text.
- The model used, SigLIP 2 (`google/siglip2-so400m-patch16-384`), is licensed under the Apache License 2.0. The original text is available at https://www.apache.org/licenses/LICENSE-2.0 .
- The explanatory documents in this repository (README) are fully reserved. Reuse is not permitted.
