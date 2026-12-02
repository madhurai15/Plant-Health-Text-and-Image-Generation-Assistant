1\. AI tools and other tools used



Tool                                                 How it was used



Claude (Anthropic), claude.ai             Helped draft and revise notebook                                

&#x20;                                         code, debug errors using screenshots, 

&#x20;                                         develop the Gradio interface, explain outputs,

&#x20;                                         and interpret the assignment instructions.

&#x20;                                         Helped draft and revise notebook code, debug errors

&#x20;                                         using screenshots, develop the Gradio interface,

&#x20;                                         explain outputs, and interpret the assignment instructions.



ChatGPT (OpenAI)                          Helped review and improve this draft project documentation.



Google Colab with T4 GPU                  Used to run the notebook and experiments.





**Pretrained models used in the project**



These models were project components, not AI assistants used to write the project:

GPT-2 small

BERT base uncased

Stable Diffusion v1.5



2\. Prompts used



The following are selected prompts from my Claude conversation, quoted as typed. They are not a complete transcript.



\## 2. Important Prompts Used



The following are selected prompts from my Claude conversation. They are shortened paraphrases, not exact quotations.



| # | Prompt | How the Response Was Used |

| 1 | Help me develop the code and structure for my Plant Health Text and Image Generation Assistant project. | Helped develop the project notebook and its main components. |

| 2 | Make the project easier and reduce execution time without removing required tasks. | Simplified the notebook settings and code. |

| 3 | The refined prompt is incorrect. Please help me fix it. | Improved the prompt-generation logic. |

| 4 | Why doesn't the generated image show cyan tomatoes? | Investigated the image-generation colour mismatch. |

| 5 | The refined prompt is correct, but the generated image is not. How can I improve it? | Improved prompt filtering and image generation. |

| 6 | Review my notebook and suggest changes to improve the output. | Reviewed the notebook and suggested corrections. |



\## 3. What I Kept and Changed



\### Work Kept from Claude

\- Notebook structure and parameter settings.

\- Text generation, fine-tuning, and BERT analysis.

\- DCGAN, VAE, and Stable Diffusion experiments.

\- Gradio interface and its main features.



\### Changes Made by Me

\- Shortened five image prompts manually.

\- Selected five agricultural website URLs for the corpus.

\- Replaced the CNN with a deeper model using flip augmentation, achieving 80.3% test accuracy.

\- Added the text-template generator, `own50.csv` writer, and replacement CNN cell outside the Claude conversation.



4\. AI Errors I Corrected



1\. \*\*Unwanted text:\*\* GPT-2 generated `<|endoftext|>` and unrelated text. I corrected the stopping and decoding logic.

2\. \*\*Fine-tuning issue:\*\* Padding tokens affected the loss. I changed training to two epochs and masked padding tokens.

3\. \*\*Incorrect refined prompts:\*\* Some prompts contradicted the requested disease. I added filtering and BERT-based ranking.

4\. \*\*Truncated prompts:\*\* Important words were cut off. I placed the user’s description first and limited the prompt to 77 tokens.



5\. Known Limitations



\- The text corpus contains about 105 scraped sentences and approximately 695 generated templates, not 800 genuine agricultural sentences.

\- `own50.csv` contains 75 generated templates, not 50 sentences written by me.

\- The text results are based on templates and do not prove strong agricultural language generation.

\- The CNN achieved 80.3% test accuracy. Stable Diffusion achieved 20% class accuracy.

\- Generated images and predictions are experimental and should not be used for professional plant-disease diagnosis.



6\. Reproducibility



The notebook was run in Google Colab using a T4 GPU with seed 8320. The reported results are taken from the saved notebook outputs.



The notebook uses the following personal parameters:

Seed: 8320

Top-k: 10

Learning rate: 3e-5

Image size: 32 × 32 pixels

GAN latent size: 128

VAE beta: 1.0

Diffusion steps: 500, cosine schedule

N: 800

Twist: 0, for the prompt-format study



Saved model files include gpt2\_plain, gpt2\_templ, dcgan\_g.weights.h5, vae.weights.h5, and cnn.keras.













