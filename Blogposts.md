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

