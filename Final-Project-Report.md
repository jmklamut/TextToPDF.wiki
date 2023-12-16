# Table of Contents

1. [Design Overview](#design-overview)
2. [Preliminary Design Verification](#preliminary-design-verification)
3. [Design Implementation](#design-implementation)
4. [Design Testing](#design-testing)
5. [Summary, Conclusions and Future Work](#summary-conclusions-and-future-work)
6. [Final Presentation](#final-presentation)

---

## Design Overview

You can find a high level description of this App by looking through the rest of the Wiki, but I will give a brief explanation here. Textidence started as an idea that a friend suggested to me: converting text messages in your sms app to pdf format on your phone. There are text to pdf converters out there, but most are not mobile applications or they are too hard to use. This was a 6 week project due to the complexity of figuring out how to access texts on your phone, converting a file to a pdf format, and writing the code in general. Additionally, I am not an Android user so downloading the emulator took a bit of time. More so, I never have created a mobile app. This is also my first project where I used TypeScript, which is a subset of JavaScript.

## Preliminary Design Verification

To make sure this app actually would be possible to develop, I split up my design verification into three tests:
1. Being able to retrieve text files from the phones system
1. Being able to parse through the file in the phone
1. Being able to create a pdf dynamically

For the first test, I figured out that every android system has a sms database in there internal directory. However, in order to access the directory, you need to be able to root your Android phone. Thankfully, the emulator I was using was pre rooted but I figured out how to root your phone regardless using a app called Magisk. 


## Design Implementation

- Provide an overview of the overall system.
- List all relevant subcomponents developed/used.
- Discuss notable aspects of your design or design practices.
- Explain your design process and challenges faced.

## Design Testing

- Write a summary of testing results from the final prototype.
- Explain the test plan, procedures, and outcomes.
- Include photos of the assembled prototype and testing results.
- Document the debugging process and challenges.
- Address any unsuccessful attempts and how you remedied them.
- Include references to demonstration videos.

## Summary, Conclusions and Future Work

- Provide a brief summary of your project.
- Discuss conclusions and changes for future design iterations.

## Final Presentation

- Choose between an in-person demonstration or a recorded video presentation.
- Clearly state the requirements for each option.
- Emphasize that the recorded presentation should be comprehensive.