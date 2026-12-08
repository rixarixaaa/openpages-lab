# NOTES
## Foundations
1. What is OpenPages? Why does it exist? 
    - OpenPages is IBM's own GRC software, that is used to manage risk tracking and compliance 
    - Financial markets have a lot of regulations and risks to manage. In order to properly manage them before things go wrong and affect the system, OpenPages helps manage controls and provides paper trail before auditors come into the scene. 

2. How does watsonx.governance relate to OpenPages? 
    - OpenPages is the GRC engine that lies under of watsonx.governance
    - OpenPages is equivalent to watsonx.gov console under the hood

3. 3 value propositions of OpenPages
    - Audit ready
    - One single unified system
    - AI governance for overall risk management 

OpenPages ecosystem architecture: 
- OpenPages is the GRC engine on the bottom; watsonx.governance sits right on top as its console is basically OpenPages, combined with AI governance, and ties AI factsheet with metadata, model inventory with list of models available, and OpenScale that is the OpenPages/governance health monitor

## Object Model 
1. Name 4 object types and how they relate
    - risk is the threat that could affect enterprise
    - control mitigates the risk
    - issue is anything wrong with the control
    - procedures and rules involve what to do
    - business process is evaluating process
2. what decides which view user sees
    - view resolution uses user profile, workflow and priority to ensure the right view is shown
3. how does a custom ML model see record data? 
    - the input comes from the object fields and relationships, which lets them see
4. why does picklist field matter for AI suggestions?
    - they help map output to the right classification by AI 

Object type and fields. 
Looking at 

## AI in OpenPages
1. Walk through what happens end to end when user clicks AI Button
    - When a user clicks the AI button, then 
2. where can prompt live and where should it live, and why?
    - Prompts can live as a wx.ai prompt, a custom model, or an Orchestrate agent. Preferably a centralized area, like a wxO agent that can be governable and observable. 
3. Difference between extension and embedded chat agent?
    - Extensions are a way to call any REST API, whereas chat agents are a chat window in OpenPages screen that can be conversational for the user. 
4. Name 4 pieces you wire for extension and embedded chat agent?
    - Need endpoint, openAPI specs, auths, response mapping 
5. Why does Map to Risk only work if suggestion matches real picklist value?
    - It will only work with a picklist value because the AI agent will take a look at the list to map the output otherwise won't know which to map to. 
6. Which auth methods do Extensions support, what's the catch on OAuth 2.0?
    - Extensions supports Basic, bearer token, api key and Oauth 2.0. OAuth 2.0 only supports IBM IAM API + MCSP. 

Document AI button you already built end to end, where prompt lives, how button calls it, how answer maps back, and what handles auth. 