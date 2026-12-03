# Final Product Requirements Document
## Inline Email Assistant

**Author:** Sebastián Debernardo Hurtado  
**Course:** Current and Future State of Generative AI

### 1. Problem and Primary User

Generative AI has become a useful tool for writing emails, improving messages, and communicating more effectively. However, using AI often requires people to leave the application where they are working, open a separate AI tool, copy the information, write an instruction, and then copy the answer back into the original application.

Although each of these steps is simple, repeating them several times a day creates unnecessary friction.

The idea behind Inline Email Assistant is to make AI available directly inside the text box where the user is already working. Instead of going to AI, the user can access AI without leaving their current task.

The primary users are university students and young professionals who frequently use AI to write professional emails. The long-term vision is to make this experience available across different applications, but the current prototype focuses only on email writing.

### 2. Central User Journey

The prototype simulates an email interface where the user receives a message asking if they are available for a meeting on Thursday at 2 PM.

The main user journey is the following:

1. The user reads the received email.
2. The user writes an instruction explaining how they want to respond.
3. The user clicks the “Write with AI” button inside the text field.
4. The assistant presents a suggested response.
5. The user can accept, edit, regenerate, or cancel the suggestion.
6. After accepting the suggestion, the response is added to an editable draft, and a confirmation message appears.
7. The user can continue editing or start a new AI instruction without leaving the page.

If the user enters an unsupported instruction, the prototype explains its current limitations and allows the user to change the instruction or continue writing manually.

The goal is to make the experience simple while keeping the user in control of the final message.

### 3. Features and Current Status

| Feature | Status | Description |
|---|---|---|
| Email interface | Functional | Displays a sample received email and a reply area. |
| Inline AI button | Functional | Allows the user to request a suggestion directly inside the text field. |
| AI response generation | Simulated | Uses prepared responses instead of a live AI model. |
| Accept suggestion | Functional | Adds the selected response to the editable draft. |
| Edit suggestion | Functional | Allows the user to change the suggested response before accepting it. |
| Regenerate response | Functional / Simulated | Displays another prepared version of the response. |
| Cancel suggestion | Functional | Removes the suggestion without changing the existing draft. |
| Acceptance confirmation | Functional | Informs the user that the response was added to the draft. |
| Unsupported input handling | Functional | Prevents unsupported instructions from producing misleading prepared responses. |
| Manual writing | Manual | Allows the user to write or edit their response without AI assistance. |
| Custom AI instructions | Planned | Would allow users to make requests beyond the supported examples. |
| Calendar integration | Planned | Could help users suggest meeting times based on their availability. |
| Integration across applications | Planned | Would make the assistant available in different applications and text fields. |

### 4. Role of AI

The intended role of AI is to understand natural language instructions and generate email responses based on the user's needs and the context of the conversation.

The intended inputs are the user's instruction, the received email, and any existing draft. The output is a suggested email response that the user can review, modify, or reject.

AI is more suitable than simple rules for the future version because users can express the same intention in many different ways. They may also want to change the tone, include specific information, or respond to different situations. Supporting all these possibilities with predefined rules would be difficult.

However, the current prototype uses a Wizard-of-Oz approach. It matches supported instructions with prepared responses to demonstrate how the experience would work. It does not use a live AI model or understand natural language.

The purpose of this approach is to test the user experience before investing time in developing a more complex AI system.

### 5. Implementation Overview

The prototype was developed in Replit with the support of Replit Agent and ChatGPT. The interface was built using React and TypeScript, and the source code is stored in a public GitHub repository.

The current implementation uses a list of supported instructions connected to prepared email responses. Each supported scenario has two response options that the user can review or regenerate.

If an instruction does not match a supported example, the system displays a message explaining that the request is not supported.

The prototype does not require an external AI API, a database, a user account, or access to real emails. It uses sample information, and no emails are automatically sent.

### 6. Product Decisions Based on Evidence

**Decision 1: Prevent misleading responses**

During peer review, one user asked the assistant to accept a meeting on Thursday at 2 PM. However, the previous version generated a response declining the meeting and proposing Friday instead.

This showed that even a professional-looking response could communicate the opposite of what the user wanted.

To address this problem, I changed the prototype so that unsupported instructions display a clear warning instead of generating an unrelated response. Testing the same instruction after the revision confirmed that the misleading suggestion no longer appeared.

**Decision 2: Add an acceptance confirmation**

Another peer recommended adding a confirmation after accepting a suggestion. Although the response was already added to the draft, the user did not receive clear feedback that the action was completed.

The revised version now displays “Added to your draft. You can keep editing below.” This makes the result of the action clearer.

**Decision 3: Keep the user in control**

Several peers mentioned that being able to edit a suggestion before accepting it was one of the most useful parts of the prototype.

Based on this feedback, I decided to keep the Accept, Edit, Regenerate, and Cancel options as central features of the product. The prototype also asks for confirmation before regeneration removes manual changes.

The revised prototype passed five browser-based test cases, including typical, challenge, invalid, and risk scenarios. These results show that the main user flow works in the tested situations. However, they do not prove that a live AI model would generate reliable responses.

### 7. Current Limitations and Next Steps

The main limitation is that the prototype only supports a small number of prepared instructions. It cannot understand custom requests, different languages, or more complex email situations.

Another limitation is that the prototype is an independent web application. It does not connect to real email platforms, calendars, or other applications. Drafts are also lost when the page is refreshed.

The next priorities for the product are:

1. Test the revised experience with more users to understand whether they find the instructions, warnings, and controls clear.
2. Explore the integration of a live AI model to support a wider range of instructions while maintaining user control and response quality.
3. Investigate how the assistant could work inside existing applications, considering technical limitations, privacy, and user permissions.

The current prototype demonstrates the central idea of the product: making AI assistance available where the user is already working. Future development should focus on making this experience more useful and reliable without removing the user's ability to make the final decision.
