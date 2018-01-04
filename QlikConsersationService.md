This class handles all natual language messages, including Qlik related messages. 

An NLP model(Dialogflow/LUIS) is trained to understand specific questions like “what is the sales for today?”, “what is the KPI for xxx”. This class has a QlikNLP instance and QlikSense instance(in QlikSenseEasy).

After it receives a message, it passes the message to QlikNLP for interpretation. It will receive a intent and entity object from NLP. Base on the object it receives, it then get objects from a QlikSense server. Finally, pass the final message back to Qlik Telegram instance.

# TelegramConversation namespace
## TelegramConversation.cs 
### public enum ResponseAction
None, OpenApp, ShowKPI, ShowDimension, ShowMeasure, ShowSheet, ShowStory.
###  public class ResponseOptions
Contains title, ID and response action.
### public class Response
Response object. Contains text message, NLP prediction object, Qlik sense object etc. This is the final form of response before being passed back to telegram class and sent to user as message.
### TelegramConversation.TelegramConversation(string ApiAiKey, string Language = "Spanish")
### TelegramConversation.TelegramConversation(string LuisURL, string LuisAppID, string LuisKey)
### TelegramConversation.ReplySync(string inText, QSUser Usr)
### TelegramConversation.Reply(string inText, QSUser Usr)
### TelegramConversation.ProcessAction(QSUser Usr, ResponseAction Action, string Value)
### TelegramConversation.ShowAMeasure(string MeasureName, QSUser Usr)
### TelegramConversation.
### TelegramConversation.
### TelegramConversation.
### TelegramConversation.
### TelegramConversation.
### TelegramConversation.
### TelegramConversation.
### TelegramConversation.
### TelegramConversation.
### TelegramConversation.

## Users.cs
## QSUsers
## QSConversationSummaryItem
## QSConversationSummary
## QSUser