

<h1>Midterm reflection</h1>
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/7094bc45-86d7-46c5-9b97-6a235966b719)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/bfab18a0-fa3f-40ae-b784-986ff060f1a7)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/2f77cbd7-41cc-4995-9b51-6c770c52e752)

Seeing these results formatted in graphs, I think overall I am a valuable team member and contribute actively to the project. Some of my lowest scores (76%, 80%, 84%) relate to proactively taking part in discussions, providing feedback etc. So that means I should be engaging a bit more with my team, rather than staying in my bubble and working on my tasks. So that's something I can improve on.

On the other hand, my feedback for my work and work ethics is quite good. So that's one of my strong points.

<h1>Oslo - trip reflection</h1>
From November 22nd to the 25th (including travel days on the 22nd and 25th), we had the opportunity to visit the theatre that provided us with our assignment.  On the 23rd and 24th, we spent the day at the theatre, in one of their performance halls.  Both of our contact persons with whom we have been in regular contact with regarding our progress and the planning of the trip were present as well and spent the majority of both days iterating on our concept. I think we can say that the product wouldn't have turned out the same if we did not get the chance to visit Oslo. It felt much better to be able to work together physically, in the very theatre that would show the play.


On the 2nd day, they invited a professional from the machine learning/AI development industry, to whom we showcased our current prototype. 


Regarding specific tasks I personally worked on, that has already been written about in the blog post about week 11. To reflect on what went well and what could have gone better specifically during this trip, we decided to make individual blogposts about it.


Since we only spent 2 working days there instead of the initially planned 5 working days (when we were still applying for the Erasmus grant), it was very important to make the most of the hours we had. 


Something that could have gone better, is that we didn't really have a testing plan in mind. Then again, our concept wasn't set in stone yet so it was challenging to pinpoint exactly what we wanted to test. 


We didn't really have a plan of approach (or not as much as we would have liked/should have) since the days/weeks before travelling to Oslo, we were busy with planning the trip &(me personally) fixing bugs that were essential to have removed before being on-site in Oslo. 


For my tasks, we were able to properly test the custom instructions, ChatGPT itself, DALL-E and the Whisper (text-to-speech and speech-to-text) API. So in my eyes, the trip was succesfull and very useful for our end result. Being able to work together with the theatre employees really boosted our creative capacity and allowed us to really show what the technology we were working with was capable of doing.


After listening to client feedback about the way the ChatGPT output appeared on screen, I worked on 3D text instead of a simple 2D text object on the screen. This made the sentences/words that were not relevant anymore slowly disappear off the screen. [Relevant blogpost here.](https://aitheatre.wixsite.com/aitheatre/post/refining-the-chatgpt-prototype-motion-capture-week-13-14-15)


As you can see in the video below, it was very interesting to see how much difference it makes to have a professional actor/actress being the facial motion capture target vs someone who has no experience acting. The amount of facial expressions of the MetaHuman while the actress was performing was much larger than when our contact person (the man with the purple sweater) was acting. This shows the importance of exaggeration with articulation so that the facial motions properly transfer to the MetaHuman.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/bae23bfe-81db-430d-9e3d-c50399dc49cb)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/27d2172e-e0de-4840-8cb7-9421d7749317)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/4c827d0e-ae38-41c7-b65a-90b5fd49d269)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/c9bbe584-e70d-4a6d-905e-dd0bc206dd6e)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/1824c078-1a4e-48d7-8e70-8c3c7c9f3951)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/17a2be85-8d0a-4afd-89fc-2a4e2298d450)

<h1>Our own ChatGPT implementation, Audience app | Nils - Week 9/10/11/12</h1>
During week 9, I started working on implementing our custom ChatGPT. This included communication with the GPT-4 Large Language Model, as well as the recently released DALL-E 3 image generation model. OpenAI also offers a Text-to-speech (TTS) and Speech-to-text (STT) API. For research purposes and to explore possible directions we can take with our concept, we decided to implement these functionalities as well. 


<h2>hatGPT 3.5 Turbo / ChatGPT-4</h2>

- Ideate, Prototype

Initially, I used ChatGPT 3.5 Turbo, which is the most-used LLM (Large Language Model), but also more technologically outdated compared to ChatGPT-4. I decided to switch to GPT-. It is more capable of providing accurate and nuanced responses. This is important, since the play requires the AI to stay in its role and understanding a prompt and intelligently provide a fitting answer contributes to the immersiveness of the performance. However, for testing the functionality itself and not the quality of the output, I will use ChatGPT 3.5 Turbo since ChatGPT 4 is much more expensive. As you can see in the image below, I used $0.67 of funds in 2 days with ChatGPT 4, compared to only $0.10 in nearly a whole month of development. That's 7x the cost, not even taking into account the usage time of ChatGPT 4.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/d93e0d10-ae8b-434e-9f61-a5b48ef189d3)

<h2>DALL-E 3</h2>

- Ideate, Prototype

On November 6th, the OpenAI DevDays took place. At this event, the newest image generation model DALL-E 3, which is the successor to DALL-E 2. The image quality of the new model is much, much better and offers more detailed and photo-realistic output. A downside is the cost per image generated, but for one night of theatre play, that cost is still only €1 at most, since image generation will only be done occasionally. The cost is also dependent on the resolution of the output image. 
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/70d0ecf9-08aa-456e-83f1-4555b671ba9c)

<h2>Text-to-speech (TTS)</h2>

- Define, Prototype, Testing

The text-to-speech API allows us to give more personality to the AI. Rather than just seeing some text appear on the screen, the audience is able to hear "the voice of the AI". This feature is not something we definitively will use in the final prototype, but it is valuable to explore the technology, for the concept and for my own personal development. 

During the testing phase, the clients asked if it was possible to train the model, by using data of their own voice recordings. However, OpenAI does not allow this functionality at the moment, regardless of if it is even possible to do this at a large scale. 

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/0f145961-761d-46f9-bf73-62ee7a888606)

<h2>Speech-to-Text (STT) - Whisper</h2>

- Ideate, Prototype, Testing

Speech-to-text allows us to conveniently use so-called "shotgun microphones", which can be pointed towards someone sitting in the audience, and their voice input is then recognized by the STT algorithm, which is converted to text and put in the ChatGPT input field. This makes it much easier to have engaging audience interaction, without an employee of the theatre having to type all audience input themselves. 


During development, I encountered an issue where Whisper would only work the first time the "enable microphone" button was clicked. After a lot of debugging, I found that it was not able to overwrite the previous audio input file. Instead, it would simply ignore any command to create a new file and use the old file for Whisper instead. More information on this these custom nodes is given in [Custom Unreal Engine nodes](https://aitheatre.wixsite.com/aitheatre/post/our-own-chatgpt-implementation-nils-week-9-10-11-12#viewer-eqdmg).

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/0a217a5c-4f2b-4b9f-afc2-439631244b8b)

<h2>ChatGPT output streaming</h2>

- Testing, Prototype, Empathize, Define

During our time in Oslo, the theatre provided us with a professional actress. That enabled us to test the Metahumans. While executing those tests, we noticed the eyes of the Metahuman also following the movement of the actress's eyes. It was too noticable to disregard, so I researched ways to keep the eye movement to a minimal. To achieve that, the text should stay in the same place. However, at that moment, all of the ChatGPT was shown at once on the screen, rather than "word for word". 

What we wanted was already implemented by the web-version of ChatGPT. On there, the words are shown with a short delay between each. That gives the illusion that the AI is currently typing out the text. With the OpenAI API and its documentation, I was able to implement this in the proof of concept. It still needed some modification on my end because  that data also needed to be sent to Unreal Engine which caused some difficulties. 


I decided to try to combine this with the TTS algorithm, to give the AI even more personality. Doing this in a realistic way is challenging. At the moment, there is a 0.32 second delay between each word output. No matter the length of the word, whether that is "hello" or "floccinaucinihilipilification", the delay is always 0.32 seconds. To do this realistically so that the word streaming is synchronized with the Text-to-speech algorithm, that delay would need to be dynamic. Currently, the level of quality of word streaming and TTS is sufficient and in my opinion it is not necessary to spend much more time on the topic.


Below, you can see a demonstration of the word streaming, as well as Text-to-speech.

https://github.com/ngmeijer/AITheatre/assets/58357808/8860886d-0f4a-474d-91b3-3023953385bf

<h2>Custom Unreal Engine nodes</h2>

- Prototype

To fix the earlier mentioned bug, I made a custom blueprint node. It is something I had never done before, so it's a useful skill to learn to become more proficient in Unreal Engine. Implementing custom functionality in blueprints allows for much more extensive possibilities, since the functionality we want might not always be available as a plugin or as base functionality. 


<h2>Prototype audience interactivity app</h2>

To test being able to have the audience interact with the theatre play, I created a relatively simple app, which enabled the user to click a button to "raise" or "lower" their hand. Eventually, this was supposed to transform into a wearable which would send that hand-state data to the Raspberry PI server, but we never ended up continuing with that concept because the project took a different direction.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/c723751e-7623-4609-aefe-b3eab70ecc2d)

In the image above, you can see the data that is received by the TCP server. Every time a person in the audience raises or lowers their hands, a status is being logged with the amount of hands raised. 

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/4d9017e8-5768-45e1-999a-8c195c3a4a74)

In this image, a testing UI is visible with buttons for changing the hand state, input fields for the server IP address and port as well as a log text to check whether or not the device connected successfully to the server.

Unfortunately, this concept never made it to actual development of the feature.

<h2>ChatGPT "Star Wars" type ChatGPT output</h2>

- Empathize, Prototype

When we had a client meeting in week 13, the client asked us if it would be possible to display the ChatGPT output like the iconic Star Wars credits scene. What they meant with that was that the words/sentences should slowly disappear into the void while new sentences are added.

The reason for this was that during our testing phase in Oslo, we noticed that the eyes of our MetaHuman would move from left to right and back when the actor that was being used for the facial animation capture was reading the output. It felt like this would break the immersion, and therefore a solution was necessary to minimize or even prevent this eye-movement. There are still some refinements to do.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/e35b1965-5900-4303-9dad-472ad9bd23cd)

<h2>Adding a menu for custom instruction setting</h2>
- Empathize, Prototype

To allow more user-friendly customization of the ChatGPT personality and other settings, we wanted a menu in which it is possible to change the custom instructions that are fed to ChatGPT. 

I divided this into 3 categories:

* Personality
* Technical Details
*DALL-E

On application startup, it checks if there is a save file with previous custom instructions. If so, it loads that file and reads the contents. For each category, it assigns the correct instructions found in the file. Otherwise if no file exists, a grey "hint-text" is shown, which acts as a placeholder. It tells the user what they should enter in the textbox.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/dd90d55a-8564-41c0-b178-d2b646ed742e)

<h2>Changing UI into tabs for ChatGPT, DALL-E & Custom Instructions</h2>

- Prototype

While the ChatGPT prototype was still in early-mid stages of development, I put everything (at that moment ChatGPT and DALL-E) on 1 screen, as you can see in the image below.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/bba70395-3810-4005-9007-a1b376efe7b4)

The left half would serve as UI for ChatGPT, and the right half would show the output of DALL-E. However, eventually this started to feel too cluttered, especially when the custom instructions menu would be added.

Now, each component has its own window. The custom instructions window is already shown in the last paragraph, so I won't show that again here.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/4a660f51-2924-420f-8835-9f829eae4c96)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/b3ff8141-64fe-488b-97c1-ff32f3d8a2e9)

<h2>Acting as a testing rabbit for Motion Capture</h2>

- Prototype, Test

While at the theatre in our time in Oslo, we played with the idea of using motion capture to be able to give even more life and personality to the AI by copying the movements of the actor. 

Back at Saxion, we were eager to test this with the motion capture suit Saxion had available. I served as the main testing rabbit, and also combined it with facial motion capture with the iPhone. It was a good learning experience for my "hardware" learning goal. 

Eventually, we tested 2 different motion capture suits. First, the most accurate suit with sensors that are all connected to a wearable mainframe which sends the motion data to the computer hosting the motion capture software. 

Second, we used a less advanced but still good enough motion capture suit, which consisted of wireless sensors for each body part. A full suit for this was not needed, only a vest and a lot of velcro bands to which the sensors were attached to. 

I also helped others putting on the motion capture suits, not just wearing them myself. For the wired suit, it consisted of correctly placing all the sensors on each body part, wiring them through the suit to the mainframe and making sure it connected properly to the computer. The other suit was less work, which only required attaching the velco straps to the person, placing the sensors and turning them on. 

Both suits were rather finnicky at times, since the wired suit's mainframe would sometimes not connect to the host. In the end, this was because the person that used the suit before us somehow broke the wearable mainframe. This is when we switched to the wireless suit. On that suit, some sensors would also not connect to the computer but that was just a matter of turning sensors off and on.


<h1>Final touches to prototype, documentation, portfolio website | Nils | Week 16/17/18</h1>

During these last few weeks of IMT&S, it was mostly wrapping up the project, such as fixing bugs, implementing small features and documenting my work. Other than that, I mainly worked on my portfolio website. 

<h2>Small features</h2>

- Prototype

To polish the prototype a bit more, I decided to add some small features. These features were the ability to change the speed at which the ChatGPT output was streamed to the screen word-for-word. 

The other feature was the ability to enable/disable the AI voice. This allows the client to save money, since the text-to-speech API is one of the most expensive parts (but still very cheap) of the prototype.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/16dd200a-a0c9-41ca-b142-da3ffc5cd3bf)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/4d825238-374e-4b81-a9d1-42cbf7f493ad)

<h2>Documentation</h2>

Documentation is important, so that the tech department at the theatre they are planning to create, can understand my workflow and recreate and improve on it with their own product. At least, that's assuming they receive our work. Besides that, it's good practice for me to document projects for a proper portfolio piece. 

That's why I have written a document (Documentation ChatGPT prototype.p[df/docx ](http://prototype.pin/)[in](http://prototype.pin/) the hand-ins) describing the overall setup of the project, grouped blueprint nodes by functionality and commented all functions in the python code. It explains all the python functions.

[Documentation ChatGPT prototype.docx](https://github.com/ngmeijer/AITheatre/files/14719828/Documentation.ChatGPT.prototype.docx)

<h1>Learning goals justification, personal reflection | Nils</h1>
Since the project took quite a different direction compared to what I initially had in mind when writing down these learning goals, they don't quite align the tasks I worked on anymore. However, I would say I still learned a lot of useful skills and knowledge, which are still very much relevant to my role of programmer.

At first, we were planning to work in Unity since that was an engine I was already highly familiar with. Making use of Unity is also what all my learning goals mention. However, since we decided the MetaHuman technology (only available in Unreal Engine) would be a core part of our project, we found that it would be a better idea to work fully in Unreal Engine. When we eventually wanted to connect several independent parts of our concept, it would be easier (or even make it possible in general) to do that since it was all in the same engine. 


However, I would have preferred to work with Unity if that would have been possible. 

I also did not mention learning Python in my initial learning goals, even though it's one of, if not the main language used in AI engineering. It now is a language I feel confident with and can add to my collection of languages I'm familiar with. 


<h2>Learning goal 1:</h2>

As a general engineer, I want to gain knowledge during IMT&S and create a intermediate understanding about how to work with input/output devices (motion capture suits, camera, microphone, lighting, other types of sensors) and implement their usage into Unity, so companies that develop interactive installations/applications can see I have the basic skills to set up a structured and scalable workflow with these types of hardware.


<h3>What did I work on for this learning goal?</h3>

[Blogpost](https://aitheatre.wixsite.com/aitheatre/post/our-own-chatgpt-implementation-nils-week-9-10-11-12)

*  "Hand-raising" application (networking)

As a first prototype to test our concept for audience interactivity with the play, I made an application in which the user would click a "raise hand" or a "lower hand" button, which would notify the state of the users' hand. Eventually, this was supposed to transform into a wearable device which would detect the motion of the device, but we never got to that stage because of shifting project priorities & directions. 


I also worked with setting up a Raspberry PI which would function as a server and communication point to the Unreal Engine prototype. The wearables (and at first the testing application) would communicate with the Raspberry PI, which would forward that data to Unreal Engine.


[Blogpost](https://aitheatre.wixsite.com/aitheatre/post/refining-the-chatgpt-prototype-motion-capture-week-13-14-15)

*  Motion capture suit - setting others up + wearing it myself.

Since MetaHuman is a core part of our product, we researched how we could combine MetaHuman with motion capture technology. This allowed us to create a much more immersive and convincing MetaHuman experience. I myself didn't end up connecting this technology to Unreal Engine. However, I still learned a lot from the process of helping someone else into the suit, properly and efficiently wiring the sensors through the suit and placing them in optimal positions. 


There also have been several occasions I have worn the suit myself, which taught me the do's and dont's of wearing a motion capture suit and how to properly moving around after doing the calibration setup. That setup took some tries initially to get right.


[Blogpost](https://aitheatre.wixsite.com/aitheatre/post/refining-the-chatgpt-prototype-motion-capture-week-13-14-15)

*  LiveLink facial motion capture

Related to the previous point (motion capture suit) but still different enough to mention seperately. I personally worked with this technology the most at the start of the project. The purpose of this was to explore the technology to see if it was worth diving into and to see how it worked exactly. We later pitched this to the client and they were very positive about it, encouraging us to continue with the technology. 


<h3>Reflection:</h3>

I would say I learned a lot about working with motion capture, both being in and out of the suit. Since I also worked with LiveLink/facial motion capture, it taught me how to set up that process in Unreal Engine and how to “render” animations, with data which comes from a recording made previously.


I also worked with setting up a communication line between wearable devices (in this case it was a prototype app on my phone and my PC acting as server), which I placed under this learning goal since it does have some sort of input/output. This taught me about networking (haven’t passed the course yet) and a bit of Python programming. 


So while the learning goal changed significantly over the course of 5 months, I still learned a lot of new skills that are applicable to my working field and relevant to future jobs.


<h2>Learning goal 2:</h2>

As an aspiring AI engineer, I want to gain knowledge during IMT&S and create an intermediate understanding of machine & deep learning (this includes deepfakes if our concept includes that topic), by doing research and implementing this knowledge into Unity. This should result in an AI model capable of performing certain tasks, such as (but not limited to) having conversations with the user. This way, I will be more employable for companies develop applications that involve ML/DL.


<h3>What did I work on for this learning goal?</h3>

[Blogpost 1](https://aitheatre.wixsite.com/aitheatre/post/refining-the-chatgpt-prototype-motion-capture-week-13-14-15)

[Blogpost 2](https://aitheatre.wixsite.com/aitheatre/post/final-touches-to-prototype-documentation-portfolio-website-nils-week-16-17-18)

[Blogpost 3](https://aitheatre.wixsite.com/aitheatre/post/our-own-chatgpt-implementation-nils-week-9-10-11-12)

Fully custom Unreal Engine plugin for:

* ChatGPT (including custom instructions setting)

Utilizing the OpenAI API through Python and a 3rd party TCP server plugin, I was able to create our own custom implementation of the Large Language Model into Unreal Engine 5.3. It's very easy to switch between the less-advanced but cheaper LLM GPT-3.5-Turbo and the newer but more expensive model GPT-4.

* Stable Diffusion

Before DALL-E 3 came out, I looked into Stable Diffusion. It's a deep learning text-to-image AI model. However, there were several big caveats to it. First of all, it required a powerful PC to generate images at an acceptable speed. Having to wait multiple minutes before an output was generated was not acceptable. During some of the tests, it even took up to half an hour depending on the amount of detail in the image. And even then, we didn't really get the result we wanted from it. 

* DALL-E 3 

Since Stable Diffusion didn't yield the results we were expecting and hoping for, we decided to wait for the API release of DALL-E 3. According to leaks and expectations, the release was scheduled for OpenAI's DevDays, which ended up being the case. In the meantime, I used the older/current-gen DALL-E 2 model. Like I expected, I only needed to change the model target to make use of the newer image generation model.

* Text-to-Speech 

To increase accessibility and the capability of using audience voice input for ChatGPT, I implemented this functionality into the prototype. With this, we'd be able to use shotgun microphones which are specifically designed for our usecase and we would get clear input data for the API to transcribe. 

* Speech-to-Text

To increase immersiveness and give more of a personality to the AI, I also researched the Speech-to-Text API. This takes in a string (collection of words/characters), sends that to OpenAI and magically provides us with an MP3 file which can be played in Unreal Engine. It's possible to choose from a set of 6 voices, to allow for more customization of the character.

Implementing all these APIs made me much more comfortable with Python, blueprints in Unreal Engine and C++. I used C++ because the functionality I needed to implement the APIs or fix bugs wasn't always provided by blueprint nodes. Therefore, it was necessary to write a custom implementation for that. 


<h3>Reflection:</h3>

In hindsight, it was way too ambitious to say I would develop my own AI language model, so instead I used the OpenAI API. This still taught me a lot of LLM, and I learned Python, Unreal Engine Blueprints and C++ in the process.


It taught me custom node programming with C++ in Unreal Engine because many functionalities I needed were not available in Unreal Engine so that required me to build it myself. It took some time to figure out how to get it working smoothly, but now I have that knowledge and are able to apply that more quickly in future projects.


<h2>Learning goal 3:</h2>

As a gameplay/general engineer, I want to gain knowledge during IMT&S and create an intermediate understanding on how I can create a smooth sound experience for an interactive prototype (an audio manager, capability to change music/SFX/voice volume, etc). I will work together with the sound designer/artist to ensure we will develop a workflow that’s convenient for all users, and will result in a pleasant experience for the user. This way, I will be more employable for smaller/indie studios as I will have more general/broad skills


<h3>What did I work on for this learning goal?</h3>

[Blogpost](https://aitheatre.wixsite.com/aitheatre/post/our-own-chatgpt-implementation-nils-week-9-10-11-12)

* Processing audio input for Speech-to-Text API output.

For this functionality, I needed to be able to detect input from my microphone, save it to a file and let the API do the processing. To record the audio, I used the default Synth component in an AudioManager 

* Processing and playing Text-to-Speech API output.

To give our character more life and make the experience more immersive, I used the TTS API. To do this, I used an external plugin (Runtime Audio Importer) which helped me import the output from the API into Unreal Engine and play it as soon as it was done processing and generating the voice.


<h3>Reflection:</h3>

Both these tasks helped me a bit with becoming familiar with audio in Unreal Engine by utitilizing the sound system and other requirements, but I expected and would have like to have worked more on this learning goal.


This learning goal faded out a bit, since we worked much less with audio than expected when composing the learning goals. I did work a bit with audio because of the text-to-speech and speech-to-text functionality in the ChatGPT prototype, but that’s about it. 


Instead, I worked on my portfolio website which still taught me plenty of new things. For example, I am now more familiar with PHP server programming (to handle communication between client-server side data transferring). I also sharpened my Javascript & HTML/CSS skills. So I would say that still suffices for the amount of work a learning goal (in this case one that’s about web development, front- & back-end) should receive.


__During the last few weeks, I spent most of my time working on my portfolio website. This was because most of my work was done and I would be more productive working on a functional portfolio website since I didn't really have one at the time.__

[Blogpost](https://aitheatre.wixsite.com/aitheatre/post/final-touches-to-prototype-documentation-portfolio-website-nils-week-16-17-18)


<h3>Describe your learning activities within the project.</h3>

*  Describe the learning activities you carried out within the various steps of the design model the teams used to develop the results of the various projects.

Design model: Design thinking

The first few weeks of the project was mostly brainstorming ideas collectively with the team. Occasionally with the clients as well, when we had one of our weekly meetings. During those meetings, they would provide feedback and we’d iterate on that, after which we’d present our findings during the following meeting. That’s how we went through the initial design thinking phases such as empathize, define, ideate and sometimes prototype. Most of the time, we also cycled through the phases individually. Especially as engineer & developer of the ChatGPT prototype, I needed to get feedback regularly and implement those ideas when & if I could. This required me to work separately a bit from the rest of my team, since they were often working on other activities unrelated to the ChatGPT prototype.

By the time we went on the Oslo trip, we also added the Test phase to this list. In Oslo, we were able to test physically and with multiple professionals from the theatre and AI development field.

*  What knowledge in the field of immersive technologies and storytelling did you gather and how did you apply it?

I learned how to work with technology such as motion capture (both body and face), several programming languages (PHP for my website, Python for ChatGPT, Unreal Engine Blueprints & C++ for the prototype)

 
*  What research methods did you use to gather this knowledge?

Desk research, field research/testing on-site & online with clients.

 
*  How will your learning activities help you to find the graduation job you are looking for?

Since I worked with Unreal Engine during this project, I am now much more comfortable with the engine. Previously, I had only worked 1 Personal Portfolio course with the engine. Now I can also include graduation internships that work with Unreal Engine in my search.

 
*  To what extent did your learning activities contribute to your desired profile as a CMGT professional?

Since I learnt about several new technologies (MetaHuman, motion capture (body & face)), this gave me a portfolio piece I am happy with and increases my portfolio diversity. This helps appeal to a wide set of employers and should make it easier to find a job that is tailored to my CMGT profile.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/5b6f6d65-a472-4d3c-80c3-b6a3637a07ec)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/ebe46b6d-5630-4ebd-a79c-8d76fdb7f016)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/b4131942-3af4-426f-8a61-e5846d74e03d)

Reflecting on this data, I can confidently say I have been a valuable member of the team, and made a good contribution the our final product. Working in this team has helped me becoming more involved in discussions, for example during brainstorming the concepts & while iterating on features. As mentioned above in the learning goal justification, I have learned a lot of new skills (Unreal Engine, Python, MetaHuman) that will help me in the professional field. 

Because of this new-found experience with Unreal Engine, I am now seriously considering applying for an Unreal Engine-specific internship, rather than limiting myself to just Unity. In the long term, this will help my career prospects significantly.

Some things that went well: going from barely any experience in Unreal Engine & Python, to feeling comfortable with both. The result of this is a nice prototype I can be proud of to be put on my portfolio. I also learned to be more involved with discussions, rather than staying in my shell and only work on my direct tasks. This increased my overall team input and influence which was a point I could improve on during the midterm.

Things that could have gone better: ask for help earlier on. I spent a bit too much time figuring out a certain problem, while I was looking in the wrong direction for solutions. If I had asked someone with a bit more experience in UE5, the solution might’ve been found earlier. 

I would say it is very doable for our client to continue (or rather, start over since that is what they want) the project with our work in mind as an inspiration. Since I wrote a documentation as best I could and organized the blueprints into commented sections, it should be very possible for a new developer to create the play.
