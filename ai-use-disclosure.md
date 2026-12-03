# Final AI-Use Disclosure

## Inline Email Assistant

**Author:** Sebastián Debernardo Hurtado  
**Course:** Current and Future State of Generative AI

### 1. AI tools used and their contributions

- **ChatGPT:** Helped me organize my product idea, plan the prototype and identify improvements. I also used ChatGPT to help me express my ideas in English (because my native language is Spanish) and to draft and revise the final PRD, the Implementation and Ethics memo, and this disclosure. It assisted with the pitch and slide preparation, including a visual reconstruction of the prototype based on its source code rather than a live screenshot.
- **Replit Agent:** Helped build and revise the React and TypeScript prototype, implement interface behavior, prepare documentation, and run browser-based tests. It helped implement the supported-example matching, unsupported-request recovery, acceptance confirmation, and clearer simulation notices.

### 2. Examples of AI assistance

The following examples show how I used AI during the project:

| Request or test input | AI-assisted work and my decisions |
|---|---|
| “Say yes, Thursday at 2 PM works for me” | This peer-feedback test exposed an incorrect decline in the original prototype. I prioritized blocking unsupported requests instead of showing an unrelated prepared response. |
| “Add a brief confirmation after accepting a suggestion, like 'Added to your draft.'” | The prototype was revised to confirm acceptance while keeping the draft editable. |
| “Lo del capstone solo pon que para contestar correos...” | ChatGPT revised the ethics memo to focus on my actual use case: scheduling interviews, communicating with my sponsor, and writing professional emails in English as a native Spanish speaker. |

The first example is a test input, the second describes a development request, and the third is an excerpt from my final-document revision request. None is a prompt sent to a live AI model by the prototype.

### 3. Human judgment and revisions

I chose the product problem based on my own experience using AI for email writing. I limited the first prototype to one email-writing scenario family instead of trying to build an assistant for every application.

After peer feedback showed that a confident-looking prepared response could communicate the opposite of the user's intention, I prioritized preventing that behavior. The revised implementation rejects unsupported instructions and offers a manual writing option. I kept the ability to edit, accept, regenerate, or cancel a suggestion because users should control their final message.

For the final documents, I reviewed the AI-assisted drafts and requested simpler English, a reference to my native language, and a more accurate description of how the product could help with my capstone. I also chose to emphasize the importance of allowing users to edit AI suggestions in my presentation.

### 4. Verification and remaining uncertainty

Replit Agent reproduced the earlier misleading response and ran five scripted cases in Chromium against the revised development preview. The cases covered typical use, a challenge, invalid input, and a risk scenario. The recorded cases passed, and TypeScript checking passed. The results, test method, and limitations are documented in the [README](README.md#3-five-evaluation-tests). The browser test script is available in [scripts/src/test-inline-email.mjs](scripts/src/test-inline-email.mjs).

I reviewed the final PRD and ethics drafts and requested changes before they were added to the repository. The written technical claims are based on the prototype documentation and recorded tests. These checks do not establish broad usability, cross-browser compatibility, or the reliability of a future live AI model. First-time user comprehension and deployment behavior still need further verification.

### 5. AI inside the product

The intended future AI feature would use the user's natural-language instruction and email context to suggest a reply. The current prototype does not use a live generative AI model. It uses a small set of authored instructions and prepared replies, with conservative text matching and an explicit unsupported-request path.

The user can review and edit a suggestion before accepting it into a draft. No email is sent, no real email or calendar account is connected, and no external AI API generates the replies. AI used to develop and document the prototype is separate from the simulated AI feature inside it.
