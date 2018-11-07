This category of API impact data integrity, it require carefully evaluation.

#Generate Journal Entry
Beside submit standard uid, token, module,action, you required to submit additional json parameter __data__

http(s)://simbiz_system_url/api.php?uid=__uid__&module=__accounting__&action=__postToJE__&token=__apitoken__&data=__jsondata__
