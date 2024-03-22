__This wikipage is a very long one, please use the sidebar on the right to navigate through the content!__

<h1>Brainstorming & technical research | Nils - week 1/4</h1>

<h2>My concepts</h2>
- Empathize, Define

We spent a lot of time brainstorming possible concepts as a team, but some individual research as well. For me, that included technical research about machine & deep learning. The research is still in progress and more questions will be added depending on what concept we end up working on. 

For now, I worked on 3 research questions which helped me learn more about how the concepts we have come up with could be implemented. As part of this research, I tried initializing a Unity project with Unity's Machine Learning package, but so far I haven't succeeded in installing the prerequisites on my laptop since Python is giving me some trouble. However, with more research and possibly some backtracking/trying on my PC at home, I'm quite confident I can get it working. After that's been accomplished, I will start working on prototyping and deepening my knowledge on the field of machine learning.

After the meeting with our clients last week on Wednesday the 27th of September, I looked at ways to implement the ChatGPT API into Unity, as that might be part of our concept if it works well. 


If I remember it correctly (I forgot to add the concepts during the relevant weeks), we had a set of "base concepts/keywords", and we all iterated on that and created our own interpretation. So, the following list are my interpretations of the concepts.


<h3>Escape room</h3>

Taken prisoner by an AI. Convince the AI (so develops a personality) to release you, the humans. Lights & sounds for immersion. Audience members can pick up/touch objects in the room, possibly as part of a puzzle. => _Wearables 

Physical imprisonment? Or only “guide the way”? Hologram installation for the AI to feel like you are actually talking to someone instead of at a screen. Structure inside structure, like “layers” in a prison. 

For choosing an option: have at least 2 “sides” the audience can stand. If everyone is wearing a bracelet with NFC, every “option” side should have an interactable object that can scan the NFC tag so it can count how many people and who chose the option. So, by scanning the wearables we don’t need live tracking of people/wearables. Since that wearable probably wouldn’t have a battery so it can’t be “running” a program that allows for live tracking. So, scanning the NFC tag allows for choosing options anyway.  

X = people standing in an area where they scan their NFC tag to show their choice. 
|Fully agree   | Somewhat agree   | Neutral  | Somewhat disagree  | Fully disagree  |
|---|---|---|---|---|
| xx  | x  |xx   |   |xxxxx  |

<h3>"Telltale"-style for the play </h3>

AI personality & storyline shaped by audience choices. Several possible endings. 

Following an R.U.R extended character in the play. Audience makes choices  

<h3>Audience selection</h3>

Randomly select someone in the audience, through app (spotlight on audience/phone/wearable lighting up.  selected person makes a choice/asks question.  

Going through all users during a selected period of time and gradually slowing down, until the selection lands on one person is a great way to build suspense and increase immersiveness. However, I’m not sure how this concept would work on its own. Rather, it could be a subconcept, as a part of something larger. 


<h3>Deepfake(s)</h3>

Several installations placed around the room. Free roaming. 

Installation description:  

A large (60-100inch) TV placed on a platform.  

A construction of plexiglass. Either a sphere (if possible to bend the plastic that way) or in a pyramid form. This allows for a holographic display. Many particles? 

Possibly combine this with deepfakes? Scan the face (and body?) of user, use that data to construct a 3D mesh which is manipulated by a deepfake algorithm. User can become the visualization of the AI (idk how possible that is) 

Combine with “AI personality shaped by audience choices”? 


<h3>Wearables</h3>
Everyone gets a wearable (bracelet?). Interact with locations/objects around the room (NFC tag). Combined with other concepts, this concept is not standalone. Wearables are more like “part of” a bigger idea. Bracelet could have some light, vibration or sound element (should we consider accessibility for blind/deaf people?). If those elements are used, it could have some kind of connection to the AI (so the computer on which the AI is running). 

<h2>MetaHumans</h2>
- Prototype, Ideate

We also made a test-MetaHuman animated video of one of our team members. We're quite happy with how it looks, and with more post-recording polishing and better lighting in the source video, it can look quite realistic.

In the first video below, you can see the source video file as well as a default face model being animated, which follows the facial movements detected in the source file.

https://github.com/ngmeijer/AITheatre/assets/58357808/fe57655b-3395-4b77-85ac-6894e16daca1

In the next video, the face motions are transferred to the actual mesh. The most work for this was waiting for the tool to do its job (training the machine-learning algorithm of MetaHumans to learn how to do the animations), and waiting for the animations to be transferred to the model.

https://github.com/ngmeijer/AITheatre/assets/58357808/82780b33-66e2-4d89-b7fb-db37d5aa060d

LiveLink demonstration:
https://www.youtube.com/watch?v=omKwFN6ZSrs 

<h2>Machine & Deep Learning Research</h2>

- Empathize

I didn't answer all the questions, since brainstorming was a priority at the time and after that, executing on the decided concept.

<h3>Technical research questions</h3>

1. What’s the difference between deep learning and machine learning? 
2. How can neural networks be implemented into Unity? 
3. How can AI be combined with advanced technology such as facial recognition (or at least detection)? 
4. How can AI be combined with technology such as audio input, and possibly translating the given input into a specific language? 
5. What are the technological limitations of introducting AI into our society? 
6. How can a prompt be summarized, retaining all the important information but removing all unnecessary characters? 

<h3>What’s the difference between machine learning and deep learning?</h3>

First, the meaning of “machine learning” as well as the term “neural networks” should be defined before moving on to “deep learning”.  

__Machine learning__

A part of the Artificial Intelligence field. It concentrates on using so-called “big data”, which is used to train an algorithm so that it can mimic human behaviour to a certain degree of perfection. Machine learning can be seen of the parent of all the things that are to be discussed next. Everything derives from machine learning. 

__Neural networks__
In Figure 1 “Neural network depiction”, you see several layers, which are categorized as Input, Hidden or Output. Directly or indirectly, all nodes in every layer are connected to each other. This means that small changes in one input node can have an enormous impact on the final output of the neural network.  

The specific neural network shown in Figure 1 “Neural network depiction” is called a “Feed forward neural network” (as found on ​(Turing, n.d.)​), as the layers through which the input data is passed is a one-way street. This means that once the input layer stops receiving input from its source (could be a sensor, a human giving commands, etc), the neural network will stop working after the stream of data has stopped. 

However, every neural network can be turned into a looping, self-sustaining network by implementing backpropagation. This means that the output data is fed back into the input layer.  

The more hidden layers a neural network has, the more complex it becomes and the more accurate the output data will be. Every subsequent hidden layer will improve the output accuracy of the previous layer, whether that is a categorization, prediction or some other type of decision.  

Every layer has a “weight” assigned to it, which is multiplied with the data received on that layer. This way, some circumstances are prioritized over others. 

__Deep learning__

The only difference from machine learning is the way each network learns, the amount of layers the network has, and how much data they use. Therefore, it makes sense to say that neural networks that can be classified as a “Deep Learning Neural Network” (DNN) are also smarter than a “Machine Learning Neural Network” (MNN), simply because the data of a DNN is more complex than that of an MNN. 

__How can neural networks be implemented into Unity?__

There are not a lot of official resources from Unity about neural networks/machine learning, besides the package they released ​(Unity, n.d.)​. However, there are a lot of blog posts, scientific papers and tutorials breaking down how neural networks “think” and how they are implemented. 

__Some software/libraries/API:__ 
* PyTorch 
* TensorFlow 

__What are the common machine learning algorithms to train an AI?__
As you can see in Figure 2 “Types of machine learning”​ (Bhatt, 2018)​, there are 3 “main categories”. 

Many different algorithms in the 3 categories 

Supervised learning is often used for classification of data. 
* Linear & Logistic Regression, Support Vector Machines, K Nearest Neighbours, Decision Tree 
__Unsupervised learning 
* K Means Clustering 
* Hierarchical Clustering 
* DBSCAN 
* Principal Component Analysis 

__Reinforcement learning__
* Q-Learning 
* SARSA | State Action Reward State Action 
* Monte Carlo 
* Deep Q Network 
* PPO | Proximal Policy Optimization 

__How are neural networks taught to “understand” human language?__

__​​References__

​​Banoula, M. (2023, 02 22). What Is Q-Learning: The Best Guide To Understand Q-Learning. Retrieved from [www.simplilearn.com](http://www.simplilearn.com/): https://www.simplilearn.com/tutorials/machine-learning-tutorial/what-is-q-learning#what_is_qlearning 

​Bhatt, S. (2018, 03 19). Reinforcement Learning 101. Retrieved from [towardsdatascience.com](http://towardsdatascience.com/): https://towardsdatascience.com/reinforcement-learning-101-e24b50e1d292 

​IBM Data and AI Team . (2023, 07 6). AI vs. Machine Learning vs. Deep Learning vs. Neural Networks: What’s the difference? Retrieved from [www.ibm.com](http://www.ibm.com/): https://www.ibm.com/blog/ai-vs-machine-learning-vs-deep-learning-vs-neural-networks/ 

​IBM Data and AI Team. (n.d.). What is a neural network? Retrieved from [www.ibm.com](http://www.ibm.com/): https://www.ibm.com/topics/neural-networks 

​IBM Data and AI Team. (n.d.). What is deep learning? Retrieved from [www.ibm.com](http://www.ibm.com/): https://www.ibm.com/topics/deep-learning 

​IBM Data and AI Team. (n.d.). What is machine learning? Retrieved from [www.ibm.com](http://www.ibm.com/): https://www.ibm.com/topics/machine-learning 

​Lague, S. (2022, 08 12). How to Create a Neural Network (and Train it to Identify Doodles). Retrieved from [www.youtube.com](http://www.youtube.com/): https://www.youtube.com/watch?v=hfMk-kjRv4c&t=14s  

​Nielsen, M. A. (2019). Neural Networks and Deep Learning. Determination Press. 

​Turing. (n.d.). Understanding Feed Forward Neural Networks With Maths and Statistics. Retrieved from [www.turing.com](http://www.turing.com/): https://www.turing.com/kb/mathematical-formulation-of-feed-forward-neural-network#why-are-neural-networks-used? 

​Unity. (n.d.). UNITY MACHINE LEARNING AGENTS. Retrieved from [unity.com](http://unity.com/): https://unity.com/products/machine-learning-agents 

https://cloud.google.com/speech-to-text/?utm_source=google&utm_medium=cpc&utm_campaign=emea-nl-all-en-dr-bkws-all-all-trial-b-gcp-1605140&utm_content=text-ad-none-any-DEV_c-CRE_654782117034-ADGP_Hybrid%20%7C%20BKWS%20-%20BRO%20%7C%20Txt%20~%20AI%20%26%20ML%20~%20Speech-to-Text%23v1-KWID_43700077206383748-aud-606988878214%3Akwd-365580379671-userloc_1010605&utm_term=KW_speech%20text%20google-NET_g-PLAC_&&gad=1&gclid=CjwKCAjw38SoBhB6EiwA8EQVLnYlIlMZa1JYFxgYLoi1oripzy59eE_qoWnzCnhU0hxFM8lahTNeMBoC6hIQAvD_BwE&gclsrc=aw.ds 

https://cloud.google.com/speech-to-text/?utm_source=google&utm_medium=cpc&utm_campaign=emea-nl-all-en-dr-bkws-all-all-trial-b-gcp-1605140&utm_content=text-ad-none-any-DEV_c-CRE_654782117034-ADGP_Hybrid%20%7C%20BKWS%20-%20BRO%20%7C%20Txt%20~%20AI%20%26%20ML%20~%20Speech-to-Text%23v1-KWID_43700077206383748-aud-606988878214%3Akwd-365580379671-userloc_1010605&utm_term=KW_speech%20text%20google-NET_g-PLAC_&&gad=1&gclid=CjwKCAjw38SoBhB6EiwA8EQVLnYlIlMZa1JYFxgYLoi1oripzy59eE_qoWnzCnhU0hxFM8lahTNeMBoC6hIQAvD_BwE&gclsrc=aw.ds


<h1>Stable Diffusion, MetaHumans (-Maya export), OpenAI - Week 5/6 - Nils </h1>
This week, I spent my time researching how to export a Metahuman character from Unreal Engine (or rather, Quixel Bridge) to Maya. There was a lot of troubleshooting to do, which included installing/deleting/reinstalling software, waiting for downloads and export but eventually I got it working and we have a workflow for importing Metahumans into Maya.

From a fellow studio member, we got the AI-model Stable Diffusion recommended, so I started researching it and making a prototype with it to see if it can be a viable tool for our concept. I will elaborate on Stable Diffusion later on in this post. Same as with the Quixel - Maya export connection, this setup took quite some troubleshooting and configuring before getting it to work in Unity.

I also researched how we should go about implementing text-to-speech & translation APIs, for which there are several options. So there are some considerations to be done in terms of financial feasability as well as technical capabilities.

<h2>Stable Diffusion</h2>
- Prototype, Ideate
It took a few installs & uninstalls to get Stable Diffusion working on the system, but eventually we could generate AI art, using the powerful GPU in the computer. 

The following prompt
```python scripts/txt2img.py --prompt "the planet Jupiter with its moons Callisto and Europa, a spaceship flying close to the atmosphere in combat with a TIE fighter, hyperrealistic, unreal engine, cinematic lighting, ultra realistic illustration" --plms --n_iter 1 --n_samples 1```
gave the image below as a result. It is not very realistic as well as unaccurate if you compare it to the prompt that was given, but the result can be improved by adjusting the parameters and working on the prompt quality. 

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/5c98882f-5ae7-4527-a3aa-b0b0c97bea52)

However, a downside of this generation method is that it takes some time, around ~50 seconds for this image, to output the result. We are not sure if that is an acceptable wait time, or if it impacts the immersiveness too much. 

A possible improvement on this could be using different AI models, as well as adding Python libraries that improve generation speed and efficiency. A popular alternative for Stable Diffusion will be discussed further down.
Another disadvantage of Stable Diffusion is that a powerful PC is required to generate images within an acceptable amount of time.

<h2>ChatGPT</h2>
- Empathize, Ideate

We can choose which LLM (Large Language Model) we can use. Most likely, GPT-3.5 Turbo will be more than sufficient for our use case but should we have a need for a more advanced interaction, the newer model GPT-4 is available. However, we should keep in mind that GPT-4 is 30x more expensive for input & output tokens. The count of output tokens can rise quite quickly as well, since ChatGPT tends to sometimes give extensive and elaborate answers. 

To ensure we stay within financial limitations, we could add to the "custom instructions" of the API that the output should stay within a certain character or word count.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/ffb273e7-4b24-41a5-a5b4-c04e336ceb66)

The "4K/16K/8K/32K context" means the maximum amount of tokens per input or output message. For our concept, it is not expected the 4K context will even be exceeded, since 4000 tokens is a lot of text already, whether that is for input or output.

<h2>DALL-E 3</h2>
-Empathize, Define

We can use this sophisticated AI image model to create dynamic content to show during the interactive experience. This image model is made by the same developers as ChatGPT. This means that the integration with our application will be easier, since ChatGPT will by default be able to interact with the generated image content.

As expected, every time an image is generated a certain cost is added to the OpenAI bill.

This cost per image depends on the resolution that is chosen. Most likely, we will be choosing the highest resolution which means $0.02 per image will be paid. Even if 50 images (which is on the high end) are generated every time the interactive experience is performed, it would only cost us $1.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/4e57ad31-426a-4801-a41f-9dd2971934ae)

An example of content that DALL-E 3 can generate is shown below. As can be seen, this image is of much higher quality compared to the output of Stable Diffusion, with a fraction of the effort & time.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/a99a89ea-0223-4fcd-a18d-db03d668ce15)
<h2>Whisper</h2>
- Empathize

An API that can help us take away a step in the interactive experience, which contributes to the whole immersiveness. Instead of having to physically type a prompt in the computer, we can use a so-called "shotgun microphone" to capture the voice(s) of the audience, which is then used as the prompt. 

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/8cfa9dd9-240e-4dca-9102-a283dbcc98f3)

The API also allows for input in a lot of languages, which is automatically translated (or at least understood) by ChatGPT. This takes away another barrier, which is that the audience would be required to speak English during the interaction. Rather, they can communicate in the language they are most comfortable with and it wouldn't break the immersiveness. 

One requirement for Whisper to work properly is that only one person can be speaking at the same time.

In the diagram below, a visualization on how the speech transcription as well as translation is handled is shown.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/53b7385a-92f6-4ce5-8cb7-ff0c915b850a)

<h2>Example calculation</h2>
We assume the interactive experience takes around 45 minutes.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/5913fcdf-26fc-484b-a64f-d500b708b392)

|   | Calculation  | Cost  |
| ---  |  ---  | ---   |
|:-:|:-:|:-:|
| __ChatGPT0-3.5 Turbo__  | 20 messages both ways is assumed  |   |
| Input  | (20 messages * 71 tokens) / 1k tokens = (1420 tokens / 1000) * $0.0010  | $0.00142  |
|  Output | (20 messages * 71 tokens) / 1k tokens = (1420 tokens / 1000) * $0.0020  | $0.00284  |
| LLM cost  |   | $0.00497  |
| --- | --- |---|
| __DALL-E 3__   | 15 images generated assumed, at 1024x1024 resolution  |   |
| Output  | ​20 images * $0.040  | $0.80  |
| --- | ---| ---|
| __Whisper (STT)__  |  15 minutes of speech to text assumed |   |
| Input  | 15 minutes * $0.006  | $0.09  |
|--- | ---|---|
| __TTS__ | ​15 minutes of text to speech assumed  |   |
| Output  | ​15 minutes * $0.015  | $0.225  |
|    ---    | ---  |---|
| __Total sum:__  |   |  ​$1.12 |

With these example values, a single instance of the interactive play would take around $1.12 to fund the full AI functionality. In conclusion, the cost for this is neglectible and easily within the range of available funding. 

<h1>Raspberry Pi as a server, re-learning Unreal Engine 5, prototyping ChatGPT & DALLE | Week 7/8 | Nils</h1>
To get started on our wearable prototype, we borrowed a Raspberry Pi 2 from one of our CMGT teachers. This mini-computer will be used as a server, to which the data from all wearable devices is sent. The built Unreal Engine application will then communicate with the server to determine the proper actions to take in the application.


<h3>The networking side

-Prototype

Setting up a server using Raspberry Pi falls under my learning goal that targets input/output devices.

It was my first time working with a Raspberry Pi, and getting involved with networking as well. So a few days were spent on getting familiar with the Raspberry Pi OS (based on Debian Linux) terminal commands, the terminal itself, and the essentials of networking. 

This included solving a DNS (= Domain Name System) connection issue first, otherwise the concept could of course not be executed. After research, I found that any network settings should be configured through the DHCP (Dynamic Host Configuration Protocol) settings. 

I was able to fix all network issues by setting a static IP address, rather than a dynamic one and using an external WiFi dongle. After this, we could get started on converting the Raspberry Pi to function as a server. While I was doing that setup, Daniel was prototyping an Arduino gyroscope & accelerometer.


__How will the Unreal Engine - RPi - Wearable communication work?__

The Unreal Engine application will communicate with the Raspberry Pi, which will exact as the server. The server receives signals from all available wearables (so all the Arduino's that are in WiFi range). These signals wil represent a raised wearable. If no signal was received, the wearable was not raised and should not be sending a signal. 


Depending on the battery capacity, which will probably not be a lot since the wearable is quite small, we can decide how many times per second an update loop is performed on the Arduino wearable. Reducing the "framerate" should cause the battery usage to decrease as well. Only sending out a signal when the wearable is raised is another reason: unnecessarily sending a signal will only drain the battery too fast. The wearables should last long enough for at least one full interactive experience duration, around 45 minutes.

<h2>Re-learning Unreal Engine 5</h2>

- Prototype

The last time I touched Unreal Engine 5 was during a Personal Portfolio course during the 2nd year., which is almost 2 years ago. That means most of the skills I learned have dimished. I have been trying to get more comfortable in Unreal Engine again these past weeks. Since my workflow is entirely based on how Unity works, it takes a lot of effort to understand how, even the simplest things, are done in Unreal Engine.


<h2>Prototyping ChatGPT & DALL-E</h2>

- Prototype, Ideate

For our concept, it is necessary to use the LLM (Large Language Model) ChatGPT, and the image generation model DALL-E (preferably DALL-E 3). It is possible to use their functionality in Unreal Engine, as there are a few plugins available made specifically for the engine. However, there are some issues with that. None of the plugins are made by OpenAI itself, so it is always a 3rd party that the application will be dependant on. Often, these plugins have not been updated in months or even years so if OpenAI changes the endpoints of their API, there is a chance the plugin stops working and break the application. That is however a risk we might have to take to get an MVP (Minimum Viable Product) off the ground. I have compared several Unreal Engine plugins to determine which fits our project best.


The [plugin ](https://www.unrealengine.com/marketplace/en-US/item/8e6957b565854fd494bb7f7fc93b50a5)I have tried first works as it should. However, when it comes to generating images it seems DALL-E 2 is used rather than DALL-E 3. When it comes to the conversational capacities of the LLM, it is also not as fast as it should be for our use case. However, we might be able to make that work, as we can explain it like "the AI is thinking carefully about what to answer" so it fits the concept a bit more. 


The output images are of lesser quality than those being generated in browser-versions of DALL-E 3, with the same prompts. The generation speed of the images is also questionable. 


The following 2 images are made with the exact same prompt:
```
An icy landscape under a starlit sky, where a magnificent frozen waterfall flows over a cliff. 
In the center of the scene, a fire burns bright, its flames seemingly frozen in place, 
casting a shimmering glow on the surrounding ice and snow.
```

The prompt was taken from OpenAI's research paper (https://cdn.openai.com/papers/dall-e-3.pdf) about DALL-E 3, to ensure the quality of the prompt is high, and with that the quality of the output image. The first image is generated by the mentioned plugin in Unreal Engine, and the second is made by Bing Creator (http://www.bing.com/images/create).

| Image generated by Unreal Engine plugin - suspected DALL-E 2   | Image generated by Bing Creator - Confirmed DALL-E 3  |
|:-:|:-:|
|![image](https://github.com/ngmeijer/AITheatre/assets/58357808/b0f1dc46-5333-4216-bfff-6751c78ef9a9)   | ![image](https://github.com/ngmeijer/AITheatre/assets/58357808/ed78dfa2-fe05-4179-a4aa-cad1d51cb924)  |

If you compare the 2 images, you can notice a significant difference in quality. The first image looks more pixel-y, much less detailed and a bit more abstract. DALL-E 2 being used is not considered a dealbreaker to me, since we can still generate visuals. But we should still consider other options. 


The next plugin I tested was [this one](https://github.com/KellanM/OpenAI-Api-Unreal), which is the plugin that was referred to by the documentation of OpenAI. This one has not been updated in well over 5 months. At the time of writing, there have been created some threads on Github, asking when the plugin will be updated for Unreal Engine 5.3. Hopefully, that includes an endpoint that targets DALL-E 3.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/de524f26-28c9-4fa0-a78e-c54052269ea5)   ![image](https://github.com/ngmeijer/AITheatre/assets/58357808/ff542805-c4fb-4137-af1c-349be9753967) 


As you can see, the images do not match the given prompt at all. Again, this is probably an issue caused by the plugin using DALL-E 2, as I suspect. My current hope is set on the plugin being updated any time now, as soon as possible. This would hopefully fix this issue. I have yet to figure out how to implement a conversation tool with the plugin. The available documentation is pretty barebones. It only consists of some blueprint screenshots and a tutorial video, which use nodes that are not available in the plugin version I am using (5.1.1), and the screenshots don't show the entire editor setup. So it is often guessing work what the developer did to get something working.


If none of these plugins work properly, it could be worth considering making our own implemetation of the API in Unreal Engine. But also for that, there are dangers to consider. As I mentioned, I don't have a lot of experience in Unreal Engine, so developing a plugin might be too much for 1 developer, especially since I am also responsible for setting up the server and get it to communicate with at least the Unreal Engine side. A possible solution for this would be to try a course on how to create that specific plugin, using [this resource](https://www.udemy.com/course/unreal-engine-creating-a-chatgpt-dalle-plugin/#reviews).

Secondly, all documentation provided by OpenAI is written in Python, or Node.js. I am not sure how the conversion from either of those languages to Unreal Engine C++ would work. 

And finally, at the moment we are already in week 8. The deadline for the final prototype might be approaching too fast to develop our own plugin.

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

*          Describe the learning activities you carried out within the various steps of the design model the teams used to develop the results of the various projects.

Design model: Design thinking

The first few weeks of the project was mostly brainstorming ideas collectively with the team. Occasionally with the clients as well, when we had one of our weekly meetings. During those meetings, they would provide feedback and we’d iterate on that, after which we’d present our findings during the following meeting. That’s how we went through the initial design thinking phases such as empathize, define, ideate and sometimes prototype. Most of the time, we also cycled through the phases individually. Especially as engineer & developer of the ChatGPT prototype, I needed to get feedback regularly and implement those ideas when & if I could. This required me to work separately a bit from the rest of my team, since they were often working on other activities unrelated to the ChatGPT prototype.

 

By the time we went on the Oslo trip, we also added the Test phase to this list. In Oslo, we were able to test physically and with multiple professionals from the theatre and AI development field.

 

*          What knowledge in the field of immersive technologies and storytelling did you gather and how did you apply it?

I learned how to work with technology such as motion capture (both body and face), several programming languages (PHP for my website, Python for ChatGPT, Unreal Engine Blueprints & C++ for the prototype)

 
*          What research methods did you use to gather this knowledge?

Desk research, field research/testing on-site & online with clients.

 
*         How will your learning activities help you to find the graduation job you are looking for?

Since I worked with Unreal Engine during this project, I am now much more comfortable with the engine. Previously, I had only worked 1 Personal Portfolio course with the engine. Now I can also include graduation internships that work with Unreal Engine in my search.

 
*         To what extent did your learning activities contribute to your desired profile as a CMGT professional?

Since I learnt about several new technologies (MetaHuman, motion capture (body & face)), this gave me a portfolio piece I am happy with and increases my portfolio diversity. This helps appeal to a wide set of employers and should make it easier to find a job that is tailored to my CMGT profile.

![image](https://github.com/ngmeijer/AITheatre/assets/58357808/5b6f6d65-a472-4d3c-80c3-b6a3637a07ec)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/ebe46b6d-5630-4ebd-a79c-8d76fdb7f016)
![image](https://github.com/ngmeijer/AITheatre/assets/58357808/b4131942-3af4-426f-8a61-e5846d74e03d)

Reflecting on this data, I can confidently say I have been a valuable member of the team, and made a good contribution the our final product. Working in this team has helped me becoming more involved in discussions, for example during brainstorming the concepts & while iterating on features. As mentioned above in the learning goal justification, I have learned a lot of new skills (Unreal Engine, Python, MetaHuman) that will help me in the professional field. 

Because of this new-found experience with Unreal Engine, I am now seriously considering applying for an Unreal Engine-specific internship, rather than limiting myself to just Unity. In the long term, this will help my career prospects significantly.

Some things that went well: going from barely any experience in Unreal Engine & Python, to feeling comfortable with both. The result of this is a nice prototype I can be proud of to be put on my portfolio. I also learned to be more involved with discussions, rather than staying in my shell and only work on my direct tasks. This increased my overall team input and influence which was a point I could improve on during the midterm.

Things that could have gone better: ask for help earlier on. I spent a bit too much time figuring out a certain problem, while I was looking in the wrong direction for solutions. If I had asked someone with a bit more experience in UE5, the solution might’ve been found earlier. 

I would say it is very doable for our client to continue (or rather, start over since that is what they want) the project with our work in mind as an inspiration. Since I wrote a documentation as best I could and organized the blueprints into commented sections, it should be very possible for a new developer to create the play.
