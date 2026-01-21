# AP Take-home Test Submission

Hello and welcome to my submission for the take-home part of the interview process. I thought it would be neatest to answer parts 1 and 2 directly here, in a wiki page that is the submission for part 3. I'm aware this is publicly available over the internet, but I haven't done anything that I couldn't have done as a member of the public, so I don't think there's anything confidential here, and to respect the privacy of the interview question I've euphemistically referred to the company as 'AP'. In any case the question is so open to individual interpretation I'm not sure how much use this attempt at answers would be!

## Step 1 - Trial, Thoughts and Proposals

### Trial

After preparation for the interview and the first call I had a grasp of what the product was aiming at solving and an extremely high level view of how it did this. I read the take-home task and decided that the best way was to dive in and give the product a user test. I'm not sure how typical a customer I am, I have limited front end development experience (it's something I do to complete backend work, when required), we don't collect telemetry data at work so I'm unfamiliar with tools like Posthog, I don't have a product that I'm trying to improve user interaction with, and I'm maybe more technical than the typical customer, but, despite this, maybe my impressions and thoughts will be of use.

#### On-boarding

I created an account, fabricated some details about my company and product (is this information just for marketing purposes? I had a look but couldn't see any way to discover or edit what I had put once I actually had an account) and put a dummy string in for the documentation address. It would maybe have been nice to be able to skip that step and do it later. Then I clicked around the user interface and developed a mental model of what was going on whereby the 'session' was the main atom of data that was analysed and a 'golden path' was one of a set of user defined classifications, with sessions being classified into them. With the 'genie' busy extracting information from the placeholder documentation URL I had input while on-boarding I decided the next task was to import some 'sessions'.

#### Sessions

This went ok, when on-boarding I had skipped integrations and on my initial explore I had easily spotted where I should pick up creating an integration. I let AP create a Posthog account for me and this turned out to be very simple. I picked some random 'mock e-commerce site' I found (https://github.com/kamalheydari/react-store-fake-api) followed the AP instructions to integrate Posthog with it and started it running. I was a bit disappointed when 'Check Integration' didn't think it was working, especially when I was able to see with the browser console that it was sending something to Posthog. After a tea break and coming back to it had worked and my first session was there!

I was keen to make progress so I had a look at my single captured session, got the gist of it; it annotates the screen capture, and had a decent grasp of the type of site and the user interaction, and then I moved on to the 'golden path' menu.

#### Golden Path

I was aware of the role of the 'golden path' and quickly understood that there seemed to be two types of path, user defined in AP itself, and user defined via the browser extension. I did the AP defined path first, I was slightly unsure what to put for 'strictness', what linking to a discovery project meant, and how well just typing steps would be understood, although the understanding of my session captured earlier in natural language reassured me that it would make a decent stab at it. After a short wait I got what seemed a reasonable analysis of my single session, but it would have been nice to try some purposefully 'ungolden' paths to check that it was analysing deviation in a way that agreed with my intuition but **unfortunately future sessions I created didn't seem to be analysed against the golden path**, obviously this is a beta feature so it's understandable.

I then installed the browser extension which seemed to work well, I took a recording of some good session, gave it a name and it reported it had uploaded it and to wait for an email. This email never came and later that session made its way into my list of normal sessions, so I think something may have gone wrong there.

#### Discovery and Genie

The 'discovery' section seemed to stay blank and I notice a 'next run date' of four days in the future, so I figured that might be some batch job that runs periodically. The 'genie' section seemed to be trying to analyse my placeholder URL for the documentation, but it hadn't failed. I noticed I couldn't modify the URL. I could've mocked up some documentation and trialled this feature, but because of time constraints I decided not to and instead to try and get some more sessions into the product.

#### More Sessions and Search 
