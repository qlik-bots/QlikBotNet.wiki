This class handles all natual language messages, including Qlik related messages. 

An NLP model(Dialogflow/LUIS) is trained to understand specific questions like “what is the sales for today?”, “what is the KPI for xxx”. This class has a QlikNLP instance and QlikSense instance(in QlikSenseEasy).

After it receives a message, it passes the message to QlikNLP for interpretation. It will receive a intent and entity object from NLP. Base on the object it receives, it then get objects from a QlikSense server. Finally, pass the final message back to Qlik Telegram instance.

# TelegramConversation namespace
## TelegramConversation.cs 
### ResponseAction enum class
### ResponseOption class
### Response class
### TelegramConversation class

## Users.cs
## QSUsers
## QSConversationSummaryItem
## QSConversationSummary
## QSUser