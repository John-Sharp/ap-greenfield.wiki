# AP Take-home Test Submission

Hello and welcome to my submission for the take-home part of the interview process. I thought it would be neatest to answer parts 1 and 2 directly here, in a wiki page that is in the repository for part 3. I'm aware this is publicly available over the internet, but I haven't done anything that I couldn't have done as a member of the public, so I don't think there's anything confidential here, and to respect the privacy of the interview question I've euphemistically referred to the company as 'AP'. In any case the question is so open to individual interpretation I'm not sure how much use this attempt at answers would be!

## Step 1 - Trial, Thoughts and Proposals

### Trial

After preparation for the interview and the first call I had a grasp of what problem the product was aiming at solving and an extremely high level view of how it did this. I read the take-home task and decided that the best way was to dive in and give the product a user test. I'm not sure how typical a customer I am, I have limited front end development experience (it's something I do to complete backend work, when required), we don't collect telemetry data at work so I'm unfamiliar with tools like Posthog, I don't have a product that I'm trying to improve user interaction with, and I'm maybe more technical than the typical customer, but, despite this, maybe my impressions and thoughts will be of use.

#### On-boarding

I created an account, fabricated some details about my company and product (is this information just for marketing purposes? I had a look but couldn't see any way to discover or edit what I had put once I actually had an account) and put a dummy string in for the documentation address. It would maybe have been nice to be able to skip that step and do it later. Then I clicked around the user interface and developed a mental model of what was going on whereby the 'session' was the main atom of data that was analysed and a 'golden path' was one of a set of user defined classifications, with sessions being classified into them. With the 'genie' busy extracting information from the placeholder documentation URL I had input while on-boarding I decided the next task was to import some 'sessions'.

#### Sessions

This went ok, when on-boarding I had skipped integrations and on my initial explore I had easily spotted where I should pick up creating an integration. I let AP create a Posthog account for me and this turned out to be very simple. I picked some random 'mock e-commerce site' I found (https://github.com/kamalheydari/react-store-fake-api) followed the AP instructions to integrate Posthog with it and started it running. I was a bit disappointed when 'Check Integration' didn't think it was working, especially when I was able to see with the browser console that it was sending something to Posthog. After a tea break and coming back to it had worked and my first session was there!

I was keen to make progress so I had a look at my single captured session, got the gist of it; it annotates the screen capture, and had a decent grasp of the type of site and the user interaction, and then I moved on to the 'golden path' menu.

#### Golden Path

I was aware of the role of the 'golden path' and quickly understood that there seemed to be two types of path, user defined in AP itself, and user defined via the browser extension. I did the AP defined path first, I was slightly unsure what to put for 'strictness', what linking to a discovery project meant, and how well just typing steps would be understood, although the understanding of my session captured earlier in natural language reassured me that it would make a decent stab at it. After a short wait I got what seemed a reasonable analysis of my single session, but it would have been nice to try some purposefully 'ungolden' paths to check that it was analysing deviation in a way that agreed with my intuition but **unfortunately future sessions I created didn't seem to be analysed against the golden path**, obviously this is a beta feature so it's understandable.

I then installed the browser extension which seemed to work well, I took a recording of some good session, gave it a name and it reported it had uploaded it and to wait for an email. This email never came and later that session made its way into my list of normal sessions, so I think something may have gone wrong there.

#### Discovery and Genie

The 'discovery' section seemed to stay blank and I notice a 'next run date' of four days in the future, so I figured that might be some batch job that runs periodically. The 'genie' section seemed to be trying to analyse my placeholder URL for the documentation, but it hadn't failed. I noticed I couldn't modify the URL. I could've mocked up some documentation and trialed this feature, but because of time constraints I decided not to and instead to try and get some more sessions into the product.

#### More Sessions and Search 

To wrap up, I felt it necessary to create some more sessions. After a bit of experimenting I couldn't work out how exactly Posthog delimited sessions, closing a browser tab didn't seem to do it and so I got long sessions that didn't have much purpose. I wanted to try being a clueless user and a perfect user but the attempts would bleed into each other. In any case, I found viewing the sessions again to be quite nice, the auto-generated descriptions came in very handy for jumping about in my long sessions. Search did something, but it was hard to tell if what it was doing was useful with my sessions lacking focus. In any case, I had enough notes for possible improvements so brought to an end my experimenting on focused on writing up.

### Thoughts and Proposals

Here is a list of friction points/bugs I encountered and initial thoughts on how the problems could be tackled

#### Insight into in-progress processes

Starting with setting up my first integration I found myself wanting reassurance that something was actually happening (or confirmation that something had gone wrong). Initial investigation suggests that Posthog should give insight into ongoing sessions so it would be nice if that was shown as soon as you set up your first integration together with UI that makes it clear that the session data is being received and maybe some reassuring text about its progress through the ML pipeline. Ideally this would be some form of pubsub over websockets (maybe MQTT), but polling would be fine too.

This point extends to the golden path recording, it would've been great if, really soon after stopping the recording, something had popped up in the golden path menu saying that a recording had been received and was being processed. As it was, getting a confirmation that the recording was successfully captured and to wait an email didn't feel like a good experience. If it failed that's unfortunate but it's good to try and tell the user whether to try again or to wait for a system problem to be remedied.

The same could be applied to the documentation parsing. I was expecting, since I gave a nonsense URL an instant failure on failure to resolve, but the spinner stayed there.

#### Categorisation of sessions by similarity to golden path

Maybe this is due to my bias based on my preconceptions, but I think it would be good to use the 'golden path' as the definition of a category and I expected the relationship between the session and the golden path to be more prevalent. When looking at the table of sessions I thought it would be nice to have a column (naming is hard, 'Categories', 'Golden Path Similarities'?) which describes the degree of similarity of the sessions to the path.

Related to this, the breakdown of a session could have the timeline marked with the intervals when the session was most like a golden path, to show that a person started doing one thing and then diverged into another.

An extension of this could be that you could aggregate over sessions and draw a graph showing what sequence of 'path's users most typically follow, eg they start out browsing their social media feed then start looking at direct messages clicking into profiles and back but 10% of users go onto browsing and interacting with posts.

#### Substitution of golden path with more ambiguous 'path'

I feel that the term 'golden' too heavily implies good when actually it is useful to categorise interactions whether they are what you want your users to be doing or not. I like the idea of a 'path group' which is a set of 'path's that the user defines to capture a category of interaction. Extending from this a 'path' isn't something the user defines themselves artificially, it is something they can cut out of observed interactions. So say users want to know about people who get lost on some page, they can use the search to find exemplars and then add them to a 'path group' designed to capture this phenomenon. Then the system can generate stats about how many of these types of interactions there are out there, and correlations, for instance, maybe people who go to the docs page very rarely get lost.

#### Metrics

On the main page of AP I thought it would be nice to have some live metrics, how many sessions are being captured, how many were processed, number of insights generated.

#### Genie

I didn't work much with the genie, but a potentially nice feature could be trying to work out to what extent documentation was followed. It would take experimentation, but I wonder how well taking the natural language description of a session and comparing it to the summary of the documentation would work. It might be useful, since documentation can also be seen as the author's view of how a product should be used, to contrast that view with reality.

#### A-B like Testing

If I was someone developing the a product and using AP as a tool I think I'd be very interested to use it to give me insights into how changes that I made impacted use. It's this idea that I wanted to explore more in Step 2. 

## Step 2 - Solving User Level Adoption on Software

### Today - User-Level solutions for software adoption

I feel that the most organic way to offer user-level solutions is to design the product correctly. I'm not a designer, but I have some appreciation of the complexity of this task, and I view that the main role of AP should be to aid this design.

Design is an iterative process, and the modern world, where it's trivial to deploy new UX to consumers and get reams of detailed telemetry data of their experience is both a blessing and a curse. It's a blessing because iteration is the best way of improving something, and a curse because there is so much scope for minute change and such volume in the feedback that separating the signal from the noise must be difficult. I believe AP could play a role in addressing that problem.

I would design a feature that enables one overarching project to have multiple 'versions' of a product underneath it, each with their own Posthog integration. I think the sessions should all exist in the same sessions table, but have a column saying what 'version' the session was captured from. Golden paths are replaced with 'path sets' which are collections of paths that represent the same category that a user wants to categorise by. When introducing a new version, users are encouraged to add the definition of a 'path' for this new for version for each 'path set' they've defined (they can mark it unchanged or not applicable).

With this done the feature can be made visible to users and useful through new UI that allows versions to be compared. A typical use case would be does moving the 'create new account button' increase how many people try and log in when they don't actually have an account.

### Tomorrow - Real-Time User-Level solutions for software adoption

This is a more difficult problem. Firstly technically, and secondly, from a UX perspective. I think it's very easy to annoy users by popping up with 'help' at the wrong moment, and the downsides are large and very easy to hit. It's great if you can come up with a useful hint at the right time, but it really is walking a tight rope.

I would approach this problem by trying to be as unobtrusive as possible, and one of my criteria for success would be that users don't even notice it. Perhaps if some section of the UI could be statically there and updated smoothly on other page changes, then it could be populated with what the system determined were the most likely next steps. The ideal helpful scenario would be a user clicking around trying to work something out and then it appears in that section of the UI.

The next part of the problem would be teaching the user how to do it 'properly'. There's one particular experience with BambooHR that stands out where it has a box of common actions and when you click on one it only offers a pop-up saying 'click up there' and a highlight of where you should click. This is personal experience, but I find this infuriating, because I never learn, I repeatedly click on the help because it is more prominent only to be told I should click somewhere else. On the other hand, if it just took me to the location then I would not know what to do when that help wasn't there. I think this is a UX problem and would guess the solution is to take the user to the location but to have the UI clearly illustrate how you got there, with a menu bar clearly highlighted, for instance, or a search text box filled in.

## Step 3 - Greenfield Repository

I've decided to produce the skeleton of a repository for the whole project, since I've found in the past working with multiple repositories cumbersome. It may well be the case that you often want to run one version of the backend code with a different ML model, but that is achievable through environment variables. If services run independently and communicate to each other over network sockets then it should be relatively straightforward to mix and match different versions of various services in development, but when you deploy something there's just one git sha to worry about and that defines the version of all different services.

Where this model does not work is with mobile apps that you can't deploy at the same time as everything else like you can a web-based frontend. But I don't think this is the case here.

Take a look around the repository for my ideas of this might progress. The README.md describes the overall project layout, I've raised some issues for tracking work on the feature and done some (extremely bare bones) wiki entries for security/privacy discussions and implementation, as well as setting up a pipeline.