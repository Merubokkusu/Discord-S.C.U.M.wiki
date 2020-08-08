### get list of DMs
```getDMs()```
```python
bot.getDMs()
```
### get list of guilds
```getGuilds()```
```python
bot.getGuilds()
```
### get list of relationships
```getRelationships()```
```python
bot.getRelationships()
```
| Relationship Type | description |
| ------ | ------ |
| 1 | friend |
| 2 | block |
| 3 | incoming friend request |
| 4 | outgoing friend request |
### send friend request
```requestFriend()```
```python
bot.requestFriend(ID)
```
### accept friend request
```acceptFriend()```
```python
bot.acceptFriend(ID)
```
### remove friend / unblock user / delete outgoing friend request / reject incoming friend request
```removeRelationship()```
```python
bot.removeRelationship(ID)
```
### block user
```blockUser()```
```python
bot.blockUser(ID)
```
### Edit Name
```changeName()```
```python
bot.changeName(Name)
```
### Set Status
| Status Type | description |
| ------ | ------ |
| 0 | Online |
| 1 | Idle |
| 2 | Do Not Disturb |
| 3 | Invisible |
| '' | Clear |
| 'TEXT" | Custom |

```setStatus()```
```python
bot.setStatus(status)
```
### Set Avatar
```setAvatar()```
```python
bot.setAvatar('Image Path')
```