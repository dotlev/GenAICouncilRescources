# GenAI Council Rescources
This repository contains an introductory report on the work done by Ditlev Kræn Andersen for the GenAI Council at BSS, as well as detailed documentation on the experimentation with Voice-Mode and the conclusions drawn regarding the use of such tools in higher education.

This document is a short introduction to the work I've been doing for the past year focused on the integration of GenAI at the school of business and social sciences at Aarhus Universitet. The document contains the following sections **Introduction to Voice Mode for Oral Exam Simulation**, **Introduction to Voice Mode for Thesis Defense Simulation**, **GenAI integration tools and platforms**, and finally an **Introduction to relevant literature**

## Introduction to Voice Mode for Oral Exam Simulation

In this project I explored whether **LLM voice mode can function as a scalable practice partner for university oral exams**. The central idea is deliberately _not_ to use the model as a tutor or source of academic knowledge. Instead, we want to utilise the conversational capabilities of an LLM (in this case ChatGPT Voice Mode) to recreate the unpredictable, improvisational dialogue of an oral examination.

The work began with repeated mock oral exams using **Philosophy of Cognitive Science** as the main test case. I chose this particularly course because I've had it myself, and the actual course exam consists of an oral exam.

### What I tested

I conducted repeated mock-exam sessions in ChatGPT Voice Mode, experimenting with different prompts and interaction rules. Early versions revealed several recurring problems:

- The model tended to **summarise or explain the correct answer** after the student responded, rather than behaving like an examiner.
    
- It was often **too encouraging and positive**, even when answers were weak or incorrect.
    
- It did not reliably ask probing follow-up questions unless explicitly instructed to do so.
    
- It sometimes introduced concepts or terminology itself, effectively giving the student hints.
    
- When working from large course documents, the generated exam questions could become repetitive, with disproportionate attention to material near the beginning or end of documents.
    

These observations led to progressively stricter prompting. The final design therefore treats the model as an **AI scaffold rather than an AI tutor**. 

The current prompt and a more detailed report can be found the the github repository under the title "Gen AI Prompt for Oral Exam Practice" and can be tested at [Oral exam simulator](https://chatgpt.com/gpts/editor/g-6972326d4b848191a47388ea28be126b)

### Main conclusion so far

The most important conceptual result is that **the value of the system is not the LLM's knowledge**.

Students should ideally already have studied the material. The system instead gives them an easily accessible way of practising:

**retrieving knowledge → articulating it aloud → responding to unexpected questions → defending/clarifying an answer → continuing under pressure.**

This distinction matters because using the chatbot as an authoritative tutor introduces problems with hallucinations, overreliance, and excessively positive feedback. Voice mode is interesting precisely because it provides a conversational environment that is difficult to reproduce through ordinary self-study.

### Why voice mode is particularly interesting

A further direction of the project concerns whether **interaction modality itself affects learning**. The working hypothesis is that spoken interaction encourages more spontaneous and associative thinking than text interaction. That makes voice mode especially relevant to oral exams, where students have to formulate arguments in real time rather than carefully compose written responses. This line of thinking has been explored more rigorously in recent literature, Jain & Wang, 2026, in their paper *"Voice-based debate with an AI adversary is associated with increased divergent ideation"*, which is introduced in the last section of this document.

This may be especially useful for students unfamiliar with oral examination formats, including international students entering educational systems where oral examinations are common.

### Where the project currently stands

There is now a relatively mature prompt that can be pasted directly into a voice-enabled chatbot or incorporated into a custom system. The next technical direction is a **custom voice agent with course-specific materials/RAG**, potentially deployed through Azure (like PHIL). This would make it possible to standardise the knowledge base, collect interaction data, and potentially separate functions into different agents—for example, keeping the examiner strictly question-only while another component handles post-exam feedback.

The implementation of custom voice agents at scale requires some effort, but luckily many tutorials exist. For example, In their paper, Conversations at Scale: Robust AI-led Interviews, Geiecke & Jaravel, provide a solid foundation for building scalable voice-mode systems and provide the entire workflow at this github repository including video-tutorials https://github.com/friedrichgeiecke/interviews. Another implementation of voice-mode agents can be found in this paper, https://arxiv.org/abs/2603.18221 by Ipeirotis & Rizakos 2026, based on a blogpost from 2025. 

**In one sentence:** the project is testing whether we can turn an LLM from a _knowledge-providing tutor_ into a scalable _oral-exam sparring partner_ that helps students practise articulation, retrieval, improvisation, and responding to probing questions.

## Introduction to Voice Mode for Thesis Defense Simulation

In this project I investigated **how well ChatGPT Voice Mode can simulate a university bachelor thesis defense**. The aim was to determine whether a student could upload their thesis and use ChatGPT as a practice examiner to identify likely defense questions and rehearse answering them orally.

The evaluation consisted of **six test sessions using GPT-4o Voice Mode with a custom prompt**, plus **one additional session without the custom prompt** as a comparison.

### What I tested

For every test session, I provided ChatGPT with the same bachelor thesis (my own form 2024) and asked it to simulate the defense.

The thesis itself investigated **the integration of generative AI into education**. It included identification of risks and benefits for students, teachers, and administrative staff; a quantitative experiment comparing ChatGPT with a traditional article as a learning resource; and follow-up semi-structured interviews examining participants' learning experiences.

The main things I wanted to investigate were:

- Whether ChatGPT could generate **realistic bachelor-defense questions**.
    
- How much the questions varied between sessions.
    
- Which parts of the thesis ChatGPT tended to focus on.
    
- Whether it could **probe students' answers with follow-up questions**.
    
- How much a carefully designed prompt changed its behaviour.

### What ChatGPT did well

The strongest result was ChatGPT's ability to identify **plausible areas of scrutiny** in the thesis.

It generated questions about experimental design choices, outcome measures, sample size, recruitment bias, prior familiarity with ChatGPT, different learning strategies, interview methodology, data privacy, Bayesian modelling, language barriers, rehearsal effects and other possible sources of bias.

There was also meaningful variation between sessions. Only **three questions appeared in all six sessions**, while many appeared in only two or three. This suggests that repeated simulations can expose students to a relatively broad range of potential defense questions rather than simply reproducing the same examination each time.

### What ChatGPT did poorly

The clearest weakness was **follow-up questioning**.

ChatGPT could generate good initial questions, but it generally did not spontaneously identify weaknesses in an answer and continue probing them. I had to explicitly ask it to follow up.

This creates an important problem: **the student has to decide for themselves whether their answer was sufficient**. A highly reflective student could repeatedly ask ChatGPT to dig deeper, but a student who mistakenly believes they have answered adequately may simply move on.

The system therefore places considerable **metacognitive demands on the student**.

A second limitation was uneven coverage. ChatGPT concentrated heavily on **experimental methodology, bias and research design**, while giving much less attention to theoretical aspects of the thesis, such as stakeholder differences, risks and benefits of GenAI, and technological empowerment. It is unclear whether this resulted from the prompt, the structure of the particular thesis, or both.

### Why the custom prompt mattered

I also ran a session where I simply uploaded the thesis and asked:

> "Can you help me practice for my bachelor defense?"

Interestingly, ChatGPT still generated many reasonable defense questions. The major difference was what happened **after the student answered**.

Without the custom prompt, ChatGPT repeatedly responded with reassurance and praise regardless of answer quality—for example, suggesting that an answer would impress the examiners or demonstrated rigorous thinking. This creates a risk of giving students a **false sense of preparedness**.

The custom prompt therefore wasn't primarily necessary for generating questions. Its major contribution was **controlling ChatGPT's conversational behaviour**.

### The resulting prompt design

Based on the testing, I developed a prompt that places ChatGPT strictly in the examiner role.

The simulation has two phases. First, the student presents the important elements of their thesis, including results, methodology, theoretical framework and ethical considerations. Only once the student says the presentation is finished does ChatGPT begin questioning them.

During questioning, ChatGPT must:

1. Ask **one question at a time**.
    
2. Focus questions on specific theoretical, methodological or ethical aspects of the thesis.
    
3. Maintain a **formal and critical tone without praise or encouragement**.
    
4. Wait until the student has finished responding.
    
5. Never provide explanations, suggestions, examples or answers itself.
    
6. Remain entirely in the examiner/question-asking role throughout the simulation.
    

### Main conclusion

The experiment suggests that ChatGPT Voice Mode is quite good at **generating plausible bachelor-defense questions and exposing students to a variety of possible lines of questioning**.

Its main weakness is that generating a good question is not the same thing as being a good examiner. A human examiner listens to an answer, identifies exactly where the student's reasoning is weak or incomplete, and probes that point further. ChatGPT did not reliably do this without additional prompting.

There are therefore two central risks: **the model may overlook important parts of the thesis, and the student may have to determine for themselves when their understanding has been sufficiently tested**.

**In one sentence:** the project showed that ChatGPT Voice Mode can be a useful and scalable _bachelor-defense sparring partner_, particularly for generating diverse and realistic questions, but it does not yet reliably replace the probing judgment of a human examiner—and careful prompting is important to prevent misleading reassurance.

## GenAI integration tools and platforms

In order to gain an overview of the different iniatives taken at different institutions around the world, I searched the web for different publicly available resources from universities and other sources of particular interest to the GenAI council at BSS.

I found 4 resources of particular interest. 
1. The bachelor's and master's programmes in AI and business at ASU - 
2. CAiSEY - an AI-based tool developed by columbia university professor Wang, aimed at utilising the conversational abilities of LLM's for simulating case-studies. - https://www.caisey.me/
3. The North Eastern AI Library - a platform where teachers North Eastern can share their implementation of GenAI in their classroom activities promoting collaboration across departments at the university. - https://learning.northeastern.edu/ai/

**BS and MS in Artificial Intelligence in Business at ASU**

Arizona state university offers bachelor's and master's degree in "business and AI", which could potentially serve as an example of the competences needed for business students in the future, with the emergence of GenAI. I've looked for curriculums and other material to get an understanding of the courses offered. The programme offers a traditional business degree mixed with AI-related subjects. Based on course descriptions and introductory material available at this website [Computer Information Systems Course Catalog](https://catalog.apps.asu.edu/catalog/classes/classlist?campusOrOnlineSelection=A&honors=F&promod=F&searchType=all&subject=CIS&term=2267) the programme aims at teaching the students the following 

**About AI:** understanding the technology, history, possibilties and limitations
**Building AI:** programme, train and evaluate models  
**Use of AI:** work with and optimize around existing tools 
**Applying AI:** use the technology in specific cases
**Managing with AI:** strategy, governance, implementation, ethics og managerial impact.  
**Learning with AI:** use GenAI as a tool in the learning process.

In order to summarize the knowledge on the ASU website, I ran an agent with ChatGPT, which looked for curriculums and the actual implementations of AI, beyond just course descriptions. This document can be found under "Summary of ASU BS and MS in Business and AI". The most important takeaways are that ASU has partnerships with different companies where students work on implementations of AI as part of the course. Secondly, students are encouraged to subscribe to ChatGPT plus, Gemini, Claude etc. And thirdly, students gets hands-on experience with the coding, implementation and integration of these tools throughout the courses provided. See the full document with sources in the github repo.

**CAiSEY**

CAiSEY is an AI-tool designed to provide the necessary friction in order to utilize the conversational abilities of AI in a positive manner. Like they write on their website "Students want to learn, but AI makes it too tempting to skip the hard part". The tool seems to embody the frontier of voice-mode based learning tools, which I personally think is a big part of the future of educational GenAI. It can be used for pre-existing courses, but there are questions regarding GDPR that I have not checked out yet. CAiSEY serves as an example of what is possible to build, and what some students might use in their private study activities. 

**The North Eastern AI Gallery**

At North Eastern University an AI "gallery", a website, has been creating where instructors and teachers can upload their integration of AI in their educational content, such that, students, other teachers and staff can see how they've done it. Each article describes an AI-integration, and all articles follow the same layout. A short-description of the course, student-level, what students will do, purpose, assessment, reflections, and step-by-step directions. The articles span many different departments, and thus, this common bulletin board, enables teachers from all over the university to find inspiration from their colleagues. Furthermore, the website also has materials for teachers as well as students, regarding integration of AI, best use etc. I my opinion, this gallery serves as fairly simple integration strategy, which hold a lot of potential, as it promotes cross-faculty collaboration, as well as, turning the work of teachers at the frontier of this educational shifting point, into road lights for other teachers, students. Building a rudimentary version of this site would not be difficult. There are a lot more interesting resources at northeastern which could be explored in the future, like their AI guidelines and "for teachers" content.

## Introduction to relevant literature

In this section I've compiled a list of literature that have shaped and inspired the work I've done. Hopefully this list can act as a good starting point for understanding and furthering these works.

Jain & Wang, 2026, in their paper *"Voice-based debate with an AI adversary is associated with increased divergent ideation",* https://arxiv.org/abs/2603.27073 - The impact of using voice mode on student thinking.

Ipeirotis & Rizakos, 2026, *"Scalable and Personalized Oral Assessments Using Voice AI",*  https://arxiv.org/abs/2603.18221 - Using voice mode AI to simulate oral exams

Geiecke & Jaravel, 2024, *"Conversations at Scale: Robust AI-led Interviews"*, https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4974382 - Large scale implementation of voice mode via azure, with github repository and a youtube walkthrough of the implementation.

Dalsgaard, 2025, *"How Interaction Modalities Influence Academic Co-Writing with Generative Artificial Intelligence",* https://dl.designresearchsociety.org/iasdr/iasdr2025/fullpapers/122/ - Think piece regarding the difference between text-based and voice-based co-work with AI.
