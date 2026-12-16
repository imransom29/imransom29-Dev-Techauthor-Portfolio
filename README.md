Reviewing enterprise authentication⁠⁠⁠ and AI model evaluation processes⁠⁠⁠⁠

Speaker 1 (00:01)
The EF probions or active directory, one of those 2, we can't use a lot of this can keep you acting less, we have some education. Even average production With the sunrise process, we're forced to go down the path of using Enterprise authentication processes whether it's aligned a business access control system, like AE or act directory. One of those 2 past we have to use for production, so its production access If we don't have a choice, we have to use one of those 2 otherwise we're violating what we said, we would do with the sunrise process, and it goes against If you're providing access BPI D less or some other mechanism that only we own, there's no visibility, and it's not under enterprise control if we're using ae or Actor directory list groups, then we have enterprise visibility. 

Speaker 1 (01:10)
So if somebody gets Supported, whatever reason they're shut down in both those systems, so it takes a model. Listen, because we maintain it, we don't have visibility to those production systems so fast environment likely. You can do that temporarily, but for production. 

Speaker 1 (01:29)
Yeah, we don't have an option. We have to use one of those 2 options. 

Speaker 2 (01:34)
Roll under 346 like preview. Can we have one more 

Speaker 1 (01:38)
Just we can create more roles, we can create a whole lot of more roles. If we need to undergo, we start putting, there's a hobbling, pretty robust, really contributing. 

Speaker 2 (02:06)
So applicative, let's discuss with the David about what we are trying to take and things to be needed in vba. What are the biggest authorisation, right? Which we needed AI request. 

Speaker 2 (02:18)
We can sort of adopting our Child yeah. Thank you, functionality. I mean, it's just that a demo, actually, we have to listen, what we have on that we have to take it to function, but then we can discuss about that area treatment. 

Speaker 2 (02:36)
Of course. 

Speaker 3 (02:43)
So basically. 

Speaker 1 (02:45)
Yes, I can see your screen. Sure, I guess. 

Speaker 3 (02:54)
So let's start up with the UR you have seen it. So currently, like for the plan, is that let's take the foundation part of the gas. So the very first thing is like taking the ap output so for apt on what do you like? 

Speaker 3 (03:10)
You are uy? Is already integrated with the apd for the user logic. So but for the user of implication and detail onputs, so so the authentication will basically handle the user logic and the pay on coding allowed the supervisor evaluation tk, access to the dd, so the remaining work night right now is that we have to benefit our service to the media in Delhi. 

Speaker 3 (03:36)
And we have to configure everything with t That is one thing we know if we want to be investment. So once we log in that how it's authenticated, that again, how again it's already indicated, but we have to use that tool to see that open eye connect So what's that? You know, it's now going to receive an access token here you can see 

Speaker 1 (04:03)
So when you type of clients 

Speaker 3 (04:10)
Yeah 

Speaker 1 (04:13)
Orchestra, couple. 

Speaker 3 (04:25)
So these are the few changes we have done after the dream solutions. So we have now added, we can see that the hope that you have seen that this is basically for the productive monitoring. Once we productionized, we need to have to technical wall production villages. 

Speaker 3 (04:44)
So once we have that we can able to, you know, lay out this whole structure for the production market. And the 3 part 3 main feature that we wanted to discuss in the more feature that we have already demoved for the LLM message at, so the idea simple that like we instead of we have to check any detail if the responses we use another lm. So once we have an LM. 

Speaker 3 (05:08)
Yes. Judge, so we can also print our room evaluated with that So once we come up, so we can have the setup evaluation for that step, so we have to select our facing projects. So yeah, that's what I'm talking about. 

Speaker 3 (05:25)
As so I think it's down right now, so it's not able to take out tracing projects, so I have to check on that part. And we have that practice with that one4 factors that we are happy with us. That is relevance is led coherence, completeness and illustration is the one we have. 

Speaker 3 (05:43)
Started all and joint refusal, so there's a nothing but the rules and with that for hallucination we are taking almost the same system from that we are having little evaluation. The if you remember about the one model frame of we are using right so whatever the system from we are using there, we have seen the system. From we are using there as well, but with that, we have modified for the other factors like, for the chunk for the refusal we are used. 

Speaker 3 (06:10)
We have just, you know, kind of changed the system from kind of. It's in the team girl who's for that, once we have that, we have to select the again scope and the time rate and the maximum spend that we wanted So yeah, right now, it's, it seems it's down, so yeah, I don't believe it could be one that's up now, so I just clicked it, I think someone is running this to Revalued, mixed soap. That weight seems down right now. 

Speaker 3 (06:39)
So this is the very first feature that we want to do like, we are doing a and after that, we are having a prompt evaluation. So the drawback, like not drawback, like why we are coming up with a prompt evaluation, is that for the llmas, in judge, we are only taking those cases that already present in the technological watch, so to have the selected prompt, which suppose cash wanting, has some prompt, right, so so cash will have selected prompts. With that and the selected prompts will be fired toward it the environment. 

Speaker 3 (07:10)
So if we go into a set of evaluation, so you can see that we can drag and drop These are the few access that I've created. Let's say for the portfolio reviews. Pass it surrounded in the wrongs over there, and I wanted to fire it to a view 8 environment and and I wanted to check with the medicination again. 

Speaker 3 (07:38)
So once we have that and we have to select what would be the scope of that, it could be span level or trace level. So let's take a span. And once we start running it So it will basically authenticate the user with the GPT supervisor so we can see that the week and every form is being sent to the GPT supervisor so yeah, this one thing we have to think over here is that we have to make it a multi credit, so right now it's taking around 1 minute for that, so we can reduce it to around within 20 seconds to or 25 seconds. 

Speaker 4 (08:15)
What user ID is it using right now of 

Speaker 3 (08:21)
Quarter. 

Speaker 4 (08:21)
Who sent to the supervide? 

Speaker 3 (08:24)
For its a debit of AI, or its epid is debit ppaid in north KB and practice with that. But that is not my for sure of But it's a combination of data. 

Speaker 4 (08:36)
We need to like be able to like So this is going to be very interesting part, right? I think we have to send the edit of the user that's locked in number one, but the ppid needs to be something that can be so whatever it has used the elit, and the PPI of the user log in It has to be has to be that 

Speaker 3 (09:03)
Shot, shut. 

Speaker 4 (09:05)
Drop dot dot hard roll. 

Speaker 3 (09:07)
Yep, then. 

Speaker 1 (09:10)
Which just seen as PG guardian, should be your scopes. 

Speaker 4 (09:21)
They should be able to like extract. I think that code cares over. 

Speaker 4 (09:36)
This one can how do you set up the different environments, UAT and terror avenola 

Speaker 3 (09:45)
Okay. 

Speaker 4 (09:51)
Like the actual endpoints regularly this one you chose U8 like you chose it to go against UAE, right? But who sets up uad points to this endpoint? 

Speaker 3 (10:02)
Oh, no, we are seeing that basically we need a committee ID for that you see that commit ID, and based on that, like we have, I mean we have that UR in leaders, right so we have set up in the city Leto, and it basically, I mean we need that UR and of that agent as well, where it is going to be present? So once we have that we need. Yeah. 

Speaker 4 (10:25)
To get set up Thank you. Can I say like every user sets it up for is it like genetics? 

Speaker 3 (10:32)
Assign data user sets of intersect evaluation. You will set it to with a debt, or it will be the innovation. So these are the two things we set up in the city report, but if we wanted to have sit, environment and other things, so we can keep it as it as well. 

Speaker 4 (10:48)
You may have very You are else right? We may have a lot of different URL so we need to I don't want every time we change to URL or add AU. RL we shouldn't have to deploy this again. 

Speaker 4 (11:03)
You know, I'm saying so we need to like, have maybe we should connect this to mongo, something like that and have a place where we can update it. 

Speaker 3 (11:12)
Okay. Yes, we can have that people like what we can do, like we can have those dwarrance with us, and we can give user that, I mean that ability to pick up to any of those environment out of that. So yeah, we can score those environment. 

Speaker 3 (11:31)
So these are the things this is the prompt evaluate evaluation. So these are the prompt I have sent and these are the the package you are seeing here right now is the hallucination right? So it's showing that what was the query that users sent. 

Speaker 3 (11:45)
So this is the summarizer key risk of the portfolio that is 80% equities, and the 20% of bond for a client, so it just make informat, and it hits the model output, you are poor here. And why this verdict is coming up, so you can see the verdict, and the hallucination, this is basically the pain score coming as 0. So the pre score 0 means that it is a battery score. 

Speaker 3 (12:10)
Then the previous score is coming as one, it is treated as a ellucination. So there's right now we are not scoring the prompt evaluation data in the mogo, so we are only storing the llms, judge. Data, so this is going to be our tutor task, as well, like, we even story prompt eval, and the golden data set evaluation, and the move to be So this is the second part. 

Speaker 3 (12:34)
Yeah 

Speaker 4 (12:36)
Is the Then, you go to one of the hallucinations, yeah? Oh, I didn't say it looks, I did here just go to the left a little. What is the verdict? 

Speaker 4 (13:06)
Context contains only in Specific doctor. 

Speaker 4 (13:25)
Yeah, this is By only concern here guys is This is meant to be for lower environment, right? So if we'd have like crummy data. There's a chance will get a whole bunch of hallucinated items. 

Speaker 4 (13:52)
But I don't know if there's a way to work around them. 

Speaker 3 (13:56)
Oh? 

Speaker 1 (13:57)
Is there any sensitive dinner too that we might have to You careless the 

Speaker 4 (14:02)
Thanks for like. I don't know this sensitive and lower environment, but 

Speaker 1 (14:12)
No. 

Speaker 4 (14:13)
This should be, but that's the other thing. 

Speaker 1 (14:19)
Full production. 

Speaker 4 (14:21)
Yeah, for production, there may be, but Just what I think we should do guys, I think if I think we should hold up putting this in production, I think we should have have a spot. We can Put it where people can run it and test it right now. I think Rahul is probably the main person who has been running this right. 

Speaker 4 (14:47)
I want product and debt to run it and use it before we Put it into production. So my guess is because I want to be very careful about one. Data number two, the authorization number three. 

Speaker 4 (15:02)
Is it actually doing what we want? There's only this 2 Does 3 primary functionalities that we have to? We have to go after? 

Speaker 4 (15:13)
Okay, the first one is being able to submit a list of prompt against a particular environment and capture the results. It doesn't even have to like even if okay. The first one is to submit a list of prompts against an environment that's it. 

Speaker 4 (15:29)
I'll leave it at that, okay, because once it goes once it does that, then at least you can go into you, can you can either go here or you can go into overwatch. And you can pull the traces, okay, so that's the step number one, that's one of the functionary, the second one is being able to submit a list of prompts against an environment and you change the models that the supervisor is using. 

Speaker 3 (15:56)
The model call that kind of thing people like, are we shifting on the like and time that suppose right right now we are having Germany, so we want it to have a different model on the flight. 

Speaker 4 (16:07)
Is it over time for the run time? So that means what we have to do ISIS basically I don't know if it falls within the service, but we might have to have multiple end points. One running with a runtime of like hiku, one might be running runtime of like Gemini etc etc. 

Speaker 4 (16:23)
So, in fact, it goes back to the previous, the distinct can't control that. But if it can, that's great, we should be able to I'm just thinking sorry, sorry. 

Speaker 3 (16:39)
For now, Deepak, like we are not switching to the model, we are just kind of taking those responses. And the context, everything and we are providing those things to the different models, so it's not something like we are switching on the plight. We are just providing those context and the responses to the different modules that is how we make the comparisons. 

Speaker 4 (17:01)
It's the other Lem as a judge, right 

Speaker 3 (17:03)
Oh, yeah, that is a little bit situation. 

Speaker 4 (17:05)
LM minister. So there's 2 model variations that we need to test one ISL LM as a judge, right is the LLM as a judge working for us the way the way it's supposed to and in that we can switch models, right, so that I think that's your model. Playground, if I'm not mistaken, right? 

Speaker 3 (17:21)
Drought, yeah, that is the model. 

Speaker 4 (17:23)
So that is one. The second thing that we also need to do is when we have new models come out, we have to change the models for the GPT supervisor as well. Now I don't know that something this tool can do. 

Speaker 4 (17:36)
We have to like relaunch the GPT supervisor with multiple models, but this tool can fire those events to to those particular endpoints, right, so we can, we can do that. To me, those are the primary ones that we want to go after those are the premediot ones we want to go after. The others are I'll be Canada. 

Speaker 4 (18:02)
I'm not sure we need it right now. I want to simplify this more than more than make it like, you know, like one tool that does everything. Let's get it working for us to be able to say hey. 

Speaker 4 (18:16)
We use this tool to once submit our list list of prompts against our end points and capture the LLM as a judge output. Okay, if we can prove that and get everybody to continuously use that, then I think we can. We have a good spot to, like, push this out any further right now, guys, I'm I've been taking, I've been thinking about this a little, but I think we should probably keep it in lower environments, and we should use it. 

Speaker 4 (18:46)
I like I want to see results for all of our releases at least 1 or 2 releases using this tool with report saying our lm as a judge gave us this much. And once we do 1 or 2 releases of that and have maybe product, use it as well then we can figure out how to push it forward. So it makes sense. 

Speaker 2 (19:11)
Yes, so that fortunately, we'll be able to be changing the model. We can retest the same drop, but which challenges since we are taking perform will be the only thing randomly we can go and change it clear, and it's a matter of part. 

Speaker 4 (19:23)
Fly and everything great. The GPT supervisor to change it, you have to redeploy, unless this thing can run a version of a GPT supervisor behind it. 

Speaker 3 (19:34)
Obviously but that is the idea that we are having with a prompt career, so the prompt of basically we will trying to replicate the GPT supervisor and once we have that we can but the initial plan that we had for the prompt, of course to change the system prompt and and so we can compare the system. Prompt, and we can run it against the same model. But if we want to switch it, then if we able to replicate it, we can able to do that as well, we can change the model as well, we can keep different model over there. 

Speaker 4 (20:06)
Yeah, so I think so. To me, I feel like the people who are going to use this right is one development us to use to create reports on how is our model, how is our GPT supervisor executing our golden data set right with the llms, a judge. How much did it hallucinate, etc, etc. 

Speaker 4 (20:25)
So in order for us to do that, we need one the ability to submit a golden data set and pointed at a particular environment right? Number two is we have to use the LLM as a judge from model D. Makes sense. 

Speaker 3 (20:44)
Yeah, yeah. 

Speaker 4 (20:46)
Which I think I think we're already doing and if we're not, then we need to like, make sure to do that. Okay, so that's the first person I use case. The second person I use case is for product to be able to go in. 

Speaker 4 (20:58)
And actually, you know, maybe in the future it doesn't have to be immediate, but it may be able to go and like change the system, prompt, or something like that, to try different prompts within the GPT supervisor right? So that's that's what product is going to want to do. What model dem is going to want to do is be able to undo what we do, which is evaluate, but number two, is be able to play with any other parameters that we have in mongo, to go and say, use this to like, like, let's say, the chunking size or not, the chunking. 

Speaker 4 (21:30)
Size by the top K number or something like that, they want to play with it, and then get the results that it would be the third persona that we need to go after. So for now, let's focus on just for us. Okay, let's focus on us to say we are going to use this to run at least 3 releases through it, to get the results that and I want to compare these results with what model Dev is producing for the release. 

Speaker 4 (22:01)
Should match? And even doesn't match, then there's a problem. There's a problem somewhere on this. 

Speaker 4 (22:07)
I want us to use that in lower environments. First, so we should run this in lower environment, use that in lower environment first before we go any further. 

Speaker 3 (22:17)
Sure, Deepak, but I have a question that when we say that model did right, so are they using the same event technique type because for them. Also, we have created a disconnect BMD evaluation current, so here they just upload and they have their own technical, the model, we are the third report we are maintaining that. Evaluation, right? 

Speaker 3 (22:39)
So this is what they are currently using the model team, so the other factor that I have already shown you this one, the AI evaluation, the prompt evaluation, the LLM S eject, so their primary, I would say, the agenda is to llms, a Judges to only get the traces from the tech. Downward watch and the prompt evaluation data has to like we are kind of piring goes prompt and we are just kind of getting those selected from the technological box. But that thing, we are not. 

Speaker 3 (23:08)
If you do with the llms yet, but what you said for the modern day right? So they are currently doing their evaluation using the wind tevaluation table so that That is one thing. And 

Speaker 4 (23:18)
This is what we need to do raw, so we cannot do a different evaluation kit from the model team us has to be aligned to them. That means any LLM as a judge prompt today. That's not in the whifty evaluation gifted. 

Speaker 4 (23:34)
I am assuming is the model depth pr prompts right that we use that they use while the Lem as a judge, we cannot use. We have to use there So in my opinion, there's 50 evaluation kit, if it's, if it does a full evaluation against the test environment and bring that back, that is what that is what we have to use. That's the only thing we have to use technically from here. 

Speaker 3 (23:59)
Oh, yeah? So the report I used to send right for the for the last 2 days. I've sent you for this evaluation. 

Speaker 3 (24:07)
Get up so there we have the 3 kind of heat for that one is having a queries based query toxic toxic sitting queries and the cultivated queries so on that very basis we make some more, you know, like factors like sensitivity and hallucination, and the retrieval and all. So we are using for this, yeah, that is what I used to send to them, okay. Okay. 

Speaker 4 (24:34)
Okay, that's good, so can you show me this? Can you show the evaluation? Can 

Speaker 3 (24:44)
So giving me to have 

Speaker 3 (25:11)
We can take change management as a whole 

Speaker 4 (25:17)
So these are the ones sensitivity, benchmarking, etc. This is all something model Dev is doing today or no. 

Speaker 3 (25:26)
Oh, there are okay. They are doing India. They are doing in the change management itself. 

Speaker 3 (25:32)
Deepak, we have three things, so it change management consists of sensitivity and toxicity, so keeping it means make the same sense like that's not taking the sensitivity yet. So okay. So it would take some time different if because it has a lot of plans. 

Speaker 4 (25:54)
This, I think this is so we should get model depth, use this Just this piece. I want them to like, run this in lower environment before we decide to Put this into into production. 

Speaker 5 (26:09)
We can also get the results using the entire team people. 

Speaker 4 (26:13)
There's such a here's what I want. Yeah, yeah, that's what I want to do. And what we need. 

Speaker 4 (26:19)
They're all in guys. Let's just focus on this. Let's focus on just this piece for now. 

Speaker 4 (26:23)
Okay, let's get this really good and then we can move on to some of the other stuff, what we need to do is capture this and Put it into our optimal releases. But before we do that, Rahul gas, I need you guys to like get their results for whatever they have and I want us to compare it should match, if it doesn't match, then there is something wrong. 

Speaker 3 (26:46)
Hope I can show you one of the results we have already with us. So 

Speaker 4 (26:52)
Give us something that compares with theirs. 

Speaker 3 (26:55)
Oh, yeah, I can show you the one I have done for the last one chain management, so this is how we did previously so 

Speaker 2 (27:25)
They produce it 3% rate, one is modern team. 

Speaker 4 (27:28)
Model D that's what we're talking about right now right? Second is depth team, that means for us. It's the same thing like model, except we are taking our reports. 

Speaker 4 (27:36)
And pushing it to hock team to say that we tested it, and here is the results. Third is the product team product team needs to be able to like go in. And Different system prompts, right, that is F. 

Speaker 4 (27:51)
Worry about that too much, but the only other thing for moral team we need to think about is whether we have the ability to modify, like the stuff that's in mongadi, like the top Kix, etc, etc, the Gemini model, something else right. Can we do that that are also as future for now? If we can just get the wind evaluation kit used by everybody and into a change management process that's good. 

Speaker 3 (28:17)
So bas Deepak so this is one of the report we generated, so this is the change management consists of that sensitivity and toxicity. So yeah, you can see. So we can show it up in a different ways, like it's a tudio scatter. 

Speaker 3 (28:30)
Basically, and this basically we are basically trying to call their methods that is their own techniques that they are using for so this is again, the 3D map, 3D scatter for that it's like how many of that prompts is passing it. So we are created a kind of we can say, you know, like some kind of A Boxes for that, like, if the reasons coming between the point 75 between 250, so we are keeping it like a need reviews here with the smmes, and if it's coming more than if it's scoring more than point 75, it's considered as a pass rate, and below that it's again, it's failing somewhere. 

Speaker 3 (29:13)
So here you can see the lowest score, it's showing for that, how do I establish an automated on a recurring, AC. So this things we can see it over rose part, I can show 

Speaker 4 (29:26)
So now does this? So we said What percentage passed? And what percentage passed for them? 

Speaker 3 (29:33)
Yeah, Deepak, so it's it's around 95%, it has it has The Pass rate, and the average singularity was 93. So yeah, if I go to 

Speaker 4 (29:44)
This match is matches, there struggle. 

Speaker 3 (29:48)
No Deepak, we never had that comparison with the model team, so that's why I used to send that in our before release pre release as a result, but we need someone to compare those results with them, maybe kebasini, and that team can do compare this results with them ok. 

Speaker 5 (30:08)
Think we can do like, so you're trying to shift the letter here at the buck, where we so I think maybe an outcome from this is a delivery of this information to the model team so that when they do theirs, they can either comparison. 

Speaker 4 (30:23)
India comparison the trade I think let's do that before we push this into product. This is good by end. I love the, I love all the fancy charting, right? 

Speaker 4 (30:32)
I think that's like, really cool. The Let's use this to for our like, let's say, a 128 release restaurant the 128 release, and let's give it to model and ask them, maybe you can work with mishardie. He's got a pretty good relationship with those guys. 

Speaker 4 (30:50)
Ask them to do a little bit of a comparison to say, you know, what do you think? Did this match? Because this is supposed to be exactly the same LLM as a judge that they're using right so it should match pretty much. 

Speaker 4 (31:02)
All of it. 

Speaker 5 (31:05)
It should, I'm sure there's a slight 

Speaker 4 (31:08)
Maybe there's a relations. 

Speaker 5 (31:09)
Yeah, going. It should be within some sort of But what is the generator report to 

Speaker 3 (31:19)
Yeah, it's kind. 

Speaker 5 (31:20)
And we can get it to them. 

Speaker 3 (31:21)
Jab, if Depending on the factor we have evaluated for it's for now, it's a only change management. It will going to create a report. It will have those queries with us and the passing percentage and the failing and where it is basically failing it will show in this report. 

Speaker 3 (31:37)
So it's a crystal time play that we created it will render everything so I have already created those fields that we wanted to have and using the UI we will petch. All those values and we will map it up 

Speaker 5 (31:53)
Nice. That it's been busy. 

Speaker 4 (32:00)
Good, now this is, get you guys. Apologise, we have to jump on the catch up call. I know I know I'm taking us in a little bit of a different direction. 

Speaker 4 (32:11)
We wanted to go into production with this, but my only concern with it is, I think there is a lot here and I think people will get confused about how to use it and what to use it for and the last thing I want to do is like this thing just dies a slow depth. So let's get let's get the wimpy evaluation kit perfected. And what I mean by that is I want model depth to say, this is cool. 

Speaker 4 (32:34)
You should use it. I want us to like use it for all of our deployments for at least 2 or 3 releases going forward, where I can publish this to octane. And say here is what we got, and then once we do that, we can talk about pushing it out into production, okay. 

Speaker 5 (32:50)
Sure Sanskrit, the API that we're using for octane, cause is available through that automation utility that A non-d created right, so we can follow the same mechanism essentially you create like a structured, Jason object, and you Pop unuse their API to publish it to obtain, we could try the same thing. 

Speaker 4 (33:17)
Yeah, in fact, it'll be good to like run our test harness through this, you know, so people don't have to struggle. 

Speaker 3 (33:24)
Obvious Deepak, we have implemented test than as well, so it's currently, so for the testan is, basically we me and Himanshi is working on that. So here we can create our own test suits with that so basically user have to come up and they have to give up the description of the test. Suits like what they? 

Speaker 3 (33:43)
What type of expected result they wanted to have? And what are the graph fuel? And what are the parameters? 

Speaker 3 (33:50)
And what are the sub agents they are looking for once they decides that we are trying to link some built corresponding to that like for an example, we have created this test suits, right, so we have to get the right now just hard coded, one of the filled with around that which is currently I think it's in the production or in the release right? So the R4 and the 261. So once we have that We can see that there is a turn one and the turn 2 right in the turn, 2 itself. 

Speaker 3 (34:20)
We can have all the expected tool, which is in this particular supervisor registry, so that is like account 360 grapual agencier graphuel agent. So this all things we can have it over here. Once we have select this. 

Speaker 3 (34:35)
So we 

Speaker 4 (34:38)
Yeah, so what I would do grow, number one is this is good. I think we need to like. So this does a lot of the API testing right? 

Speaker 4 (34:46)
I think we're going to get into very quickly UI testing and things like so what you should do is talk to Raj cats, maybe you and Rahul can talk to Raj and see if you can pull in his entire test suite into this and see if we can run that using this so that way. Anybody can come in and point it at a particular environment and run it Okay, so two things, winty evaluation kit's harden that and make sure that we're, you know, we're using it on all of our change release management, and number, 2 is the test harness. 

Speaker 4 (35:27)
Don't get that thing running and let's let's use it on a few releases. And let's Hard in that. And then once we harden that, we can figure out where we want to take this, make sense. 

Speaker 3 (35:38)
Sure, okay. 

Speaker 4 (35:40)
Let me jump on this. I recall, guys. I appreciate it. 

Speaker 4 (35:42)
A nice nice job on this. There's a lot of work that's gone into this. We just have to make sure that we're positioning it properly. 

Speaker 4 (35:50)
And people are using it, you know, so sometimes the more you have, the more confusing it gets to people that get very focused here, the two things we want people to use it's hard and goes in there once that's up there, then we can keep adding more stuff and release it. Okay. 

Speaker 3 (36:06)
Sure, that's good. 

Speaker 4 (36:07)
Awesome live, thanks. 

Speaker 3 (36:10)
Time, thank you. Everyone You know? It's se Mat Kariya, it's hot spot. 

Speaker 4 (36:40)
Full of hand. 

Speaker 3 (36:42)
Oh, man, no man, no man. 
