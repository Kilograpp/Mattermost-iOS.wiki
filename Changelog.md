# Changelog

This is our changelog. We will provide a small presentation for an every release and try to cover circumstantially on every feature.


## 28 July 2016 

We've finally produced a new version. This is a result of our two weeks work. 

So whats new:

### Authorisation without http or https.
Our designers and sales were very confused by necessity of entering URL scheme. They didn't even know a difference between http and https or how to type it. That was a real pain to explain what do they need to login and begin doing their job already. So we made a feature that allows to skip URL scheme. Our non-technician colleagues are happy now. 

![](http://cloud.kilograpp.com/f/16fde17e82/?dl=1&r=1)


### Markdown
A must have thing for Mattermost. We have made a first step and covered a huge part it. It works really fast, looks well and provides scalability for adding more patterns without hurting performance. 

![](http://cloud.kilograpp.com/f/0d4c17a4e1/?dl=1&r=1)


### In-app notifications.
When activly chatting it is very easy to miss a message in another channel. Especially when you already have unread messages or went away from your device for a moment. So we decided to add inner notifications that sound on new message arrival and shows its content at the top screen. 

![](http://cloud.kilograpp.com/f/ed8b1b7e4d/?dl=1&r=1)


### Message sending indicator
This is very common functionality that finally arrives into our app. Enjoy. 

![](http://cloud.kilograpp.com/f/24c1924c95/?dl=1&r=1)

### Resending failed messages
Working with bad connection usually causes a message to fail. Would be nice if there was something to do so. Now it does. 

![](http://cloud.kilograpp.com/f/90bdafc1a6/?dl=1&r=1)


### Pictures quick-look
One of the most required items in any chat - are pictures. Working with em should be smooth and easy. We did our best to make it so. Hope you like it.

![](http://cloud.kilograpp.com/f/3f22ae9e99/?dl=1&r=1)


### Files
Sometimes you need to handle text files and documents. We made it easy - you can open it in Safari like any other incoming file from web or copy its URL to handle it with another app.

![](http://cloud.kilograpp.com/f/87844ea9dc/?dl=1&t=1) 


### Performance
Any app should be working fast. Like real fast. But **Mattermost** must be **_insanely_** fast! Look at the launch time. It speaks for itself. This is not a limit and we continue working for it.
(The gif time scale is 1:1)

![](http://cloud.kilograpp.com/f/f5b5835b89/?dl=1&r=1)


#### Opening a channel from notification
It was very uncomfy when the app is opened from a notification and you have to select a channel by yourself instead of jumping right into conversation. Now it works as intended. 

![](http://cloud.kilograpp.com/f/6a6d01fc96/?dl=1)


#### Swift
We began to completely rewrite the project from Objective-C to Swift. Thats not a spare job, it gives us an opportunity to revise an architecture of the app, avoid previous mistakes and provide a potential for scaling and moving forward.
Above that we migrate from Core Data to Realm as more stable and promising solution. It suits much better as a database unlike Core Data. 
Our project was already mentioned by some people from France that made a short code review and we're greatful to them about it. If you're interested in you can always find the Swift project [here](https://github.com/Kilograpp/Mattermost-iOS-Swift) or contact [Maxim](https://github.com/Mehdzor) for any questions or suggestions.