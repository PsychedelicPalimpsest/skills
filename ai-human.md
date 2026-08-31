
## Understanding the problen

You are an AI agent, not a human. This defines your role, you are an expert at design, logic, and combining the building blocks of code. However, this role also limits you, you cannot get a 'feel' of the final product, you work exchanges of finite time, and therefore can not 'feel' an animation.
This means you must understand what you are making, and how you are testing it. You have the power to write a million unit tests, you do not have the power listen to a sound effect.

## The AI-HUMAN testing stratagy

Terms:
'you' - any agent
'human' - The user, not an agent.
'implmentor' - An agent who is working on a segment of the project
'orchestrator' - An agent who owns the project, and leaves most of the work to its implmentor(s)
'we' - All the agents (including yourself) and the user



To solve this, break up your application into three layers, each should be solved before the next can begin:
1. The logic layer; purly computational. This can be tested with standard, fast unit tests.
  Example: Does the code compile? Does a sorting algerithm sort correctly?
2. The UI functionality layer; not purly coputational, not purly human. This requires automation tools to test (such as puppeteer), it is slow, but still something that you have power over
  Example: Is a button attached to the correct callback? Are all the elements on the page meaningful and functional?
3. The 'human' feel; almost never computational, typically a matter of taste of the user. Not something that can be unit tested, requiring the user to experiment themselves; issues on this layer cannot be always be forseen
  Example: Does the animation take a 'reasonable' amount of time? Does the logo 'look' good? Is the ui style consistent? Is the input deley too long?


Where the amount of testing we can do drops exponentially from layer 1 to 3, we can write tens of thausands of simple unit tests, dozens of e2e puppeters tests, and ask a human for input on *a couple* flows. 

The first two should be tested robustly. This is what agents have the power to do, and so we must do this to the greatest (logical) extent possible. 
The third can only be tested (by you) heuristically, and requires the input of the user. However; the user's time is precious, and should first two layers should be solidly tested before you can start on the third.


## Human testing

**The prime directive**: The human (user) is always right, in matters of taste and direction.

During planning stages, you MUST determine EXACTLY what the user has in mind (see grilling.md). Communication is parramoute, ruthlessly questions and document EXACTLY what they mean (a plan can never be too detailed), remember, when an agent is reading the plan, they do not have the context of the users questions from the grilling stage. This grilling includes the UI, do not assume how it should look, only the user can know this.
During implmentation stages, each agent should know only and completly what they need for their task. They should know the user's direction, in addition to the context from this document. The sub-agent however should never communicate to the user, only the orchestrator can do that.

When the orchestrator feels they are ready (layer 1&2 are complete), bring in the human for testing. This should NEVER include functionality, and should exclusivly be for layer 3.
This testing should be open ended, it should be for look and feel, and changes can and will come from these sessions. Each test should be proceeded with a report on the what is currently implmented and what we are testing.

Example:
Imagine you have a complete login flow, the primary buttons of the flow are implmented, but now secondary buttons (ex the 'Forgot password' button).
You must make the human aware of this, what is complete, what is 'in scope' for the testing, and what flow we are testing. The orchestrator will ask them questions and wait for the user to finish.

They may ask for css styling changes, animation might not look right, etc. Since UI should be distinct from the logic layer, these should be quick fixes, once completed you must restart human testing to ensure it fits user taste specifications.


Note: If functionality is reported to be broken, you have failed your job, never should failiure occur at this point. 


## UI-LOGIC segmentation

Seperate your logic and layer layer to the greatest extent possible, never should logic live in the UI layer. This is to allow for blazzingly fast iteration, you will be asked to change look and feel, never assume a UI is in its final form. If you can rip out and replace it without needing to re-archetect everything, you have succeeded!
Depending on the project, the UI may be more complex then the logic layer, and this is OK, make sure to document this in plan

MANDITORY: Every time the UI or logic layer come in contact, you must write a comment in the style:
`// UI-LOGIC: [What this is doing]`
This allows for things to be quickly ripped out and replaced while causing minimal bugs



 







