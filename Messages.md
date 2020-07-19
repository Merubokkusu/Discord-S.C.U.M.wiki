### get message(s)
```getMessage(ChannelID,num=1)```
```python
bot.getMessage("383003333751856129")
```
### send text message
```sendMessage(ChannelID,message,tts=False)```
```python
bot.sendMessage("383003333751856129","Hello You :)")
```
### send file
```sendFile(channelID,filelocation,isurl=False,message="")```
```python
bot.sendFile("383003333751856129","https://thiscatdoesnotexist.com/",True)
```