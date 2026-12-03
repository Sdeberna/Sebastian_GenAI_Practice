# Implementation and Ethics

## Inline Email Assistant

**Author:** Sebastián Debernardo Hurtado  
**Course:** Current and Future State of Generative AI

### 1. Why I Chose This Problem

I decided to work on this project because I frequently use AI in my daily life, especially when writing emails and improving messages. As an international student whose native language is Spanish, I often use AI to communicate more clearly and naturally in English.

However, I noticed that every time I wanted to use AI, I usually had to leave the application I was using, open a separate AI tool, copy information, and then return to my original task.

This made me think about why users need to go to AI instead of having AI available where they are already working.

My idea was to create an assistant that could work directly inside any text box. For this project, I decided to focus on email writing because it is a common activity and a good way to demonstrate the main idea without making the prototype too complex.

I believe AI can add value because people communicate in different ways and have different needs. A traditional system based on rules would have difficulty understanding all the possible instructions a user could write. A generative AI model could eventually understand these instructions and provide more personalized responses.

However, the current prototype only simulates this behavior using prepared responses.

### 2. My Experience Building with AI

Throughout this project, I used ChatGPT and Replit Agent as development tools. ChatGPT helped me organize my ideas, define the scope of the product, understand the assignment requirements, and identify possible improvements. Replit Agent helped me build the interface, develop its functionality, fix problems, and test the prototype.

One of the things that surprised me was how quickly I could turn an idea into a working prototype. Instead of spending most of my time writing code, I could spend more time thinking about the user experience and the value of the product.

However, I also learned that building with AI does not mean that every decision should be made by AI.

One of the initial suggestions from ChatGPT was to handle unclear instructions and rely on the user's ability to review, edit, or cancel a response as protection against incorrect suggestions. After reviewing the peer feedback, I changed this approach because I realized that giving users the option to correct a mistake was not always enough.

For example, one of my classmates asked the assistant to accept a meeting on Thursday, but the prototype returned a response declining it. Instead of depending only on the user to notice the mistake, the revised prototype blocks unsupported requests and explains the limitation.

This experience showed me that AI can help develop a product, but human judgment is still necessary to decide which problems are important and how to solve them.

### 3. Ethical Risks and Safeguards

**Risk 1: Over-reliance on AI**

One of the biggest risks of this product is that users could trust an AI-generated response without reading it carefully.

An email can look professional and convincing while communicating something completely different from what the user intended. This could create misunderstandings, affect professional relationships, or lead to incorrect commitments.

To reduce this risk, I designed the prototype so that users must review and accept a suggestion before it becomes part of their draft. They can also edit, regenerate, or cancel it.

After receiving peer feedback, I added another safeguard that prevents unsupported instructions from producing unrelated prepared responses.

However, these safeguards do not completely eliminate the risk. In a future version with a live AI model, users could still accept incorrect information without reviewing it. Additional testing would be necessary to understand how users interact with these warnings and controls.

**Risk 2: Data Privacy**

A future version of this product could have access to emails, documents, calendars, and other personal information.

This creates an important privacy concern because users may not always know what information the AI can access, where that information is being processed, or whether it is being stored.

The current prototype avoids this risk by using sample information. It does not connect to real email accounts, access personal calendars, or send information to an external AI model.

In the future, I would want users to have control over what information the assistant can access. The product should only request the information necessary to complete a specific task and clearly explain how that information is used.

Privacy should be considered from the beginning of development, rather than added after the product is already working.

### 4. Connection to Course Concepts

**Cognitive Offloading vs. Cognitive Surrender**

One of the concepts from class that I found most relevant to my project was the difference between cognitive offloading and cognitive surrender.

Cognitive offloading happens when we intentionally use a tool to reduce our mental effort so we can focus on more important tasks. Cognitive surrender happens when we allow AI to think or make decisions for us without questioning its results.

My product is intended to support cognitive offloading. It helps users save time when writing emails, but the user should still decide what they want to communicate.

The review, edit, accept, and cancel options are important because they encourage users to remain involved in the process. I want the assistant to reduce unnecessary work without taking away the user's ability to think and make decisions.

**Capability-Reliability Gap**

Another important concept from class was the capability-reliability gap. A technology can show impressive capabilities in certain situations without being reliable enough to use in every real-world situation.

I experienced a small example of this during my project. The original prototype worked well when users entered the expected instructions, but it failed when someone asked for the opposite response.

Although my prototype uses simulated AI, this experience helped me understand why a successful demonstration is not enough to prove that a product is reliable.

The revised prototype passed five browser-based tests, including a risk case and an invalid input case. However, these results only demonstrate that the tested interactions work. They do not prove that a future AI model would understand every instruction or always provide an accurate response.

### 5. What I Learned

One of my biggest lessons from this project is that building a product with AI is easier than building a product that users can trust.

AI tools make it possible to create prototypes quickly, but speed does not guarantee that a product solves the right problem. Receiving feedback from real users helped me identify problems that I had not considered during development.

I also learned that adding more features is not always the best way to improve a product. Sometimes, making an existing feature clearer, safer, and more reliable can create more value than introducing new functionality.

This changed the way I think about AI products. I believe AI should help people become more productive, but it should not remove their responsibility for important decisions.

### 6. Application to My Capstone

For my capstone project, I frequently need to send emails to schedule interviews, follow up with people, and stay in contact with my sponsor. Since Spanish is my native language, writing professional emails in English sometimes requires extra time and effort.

An assistant like the one I designed could help me maintain a professional and natural tone without spending too much time thinking about how to express my ideas in English. This would allow me to focus more on the actual work of my capstone while still being responsible for what I communicate.
