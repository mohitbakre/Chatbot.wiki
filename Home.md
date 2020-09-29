Welcome to the Chatbot wiki!

Software installation using Chatbot

Following is the high level architecture of Chatbot:
1) User initiates Conversation with Webchat
2) Webchat connects to Digital experience platform using webapi
3) Azure LUIS is backend platform for Chatbot
4) Webchat integrates with AD for native user authentication
5) Azure bot service integrates with SCCM
6) user request flow shown below:

User Webchat==>Azure Bot Service==> AD==>SCCM==> Software gets installed on User machine post trigger from Azure Bot service.
