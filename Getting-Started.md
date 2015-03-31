##Welcome to the Tracely-Unity-Android wiki!

In this section we will walk you through Tracely Unity-Android plugin integration. In few simple steps we'll try to show you that in easiest way. 

Let's Start!

###Download And Installation

At first, you need to download Tracely SDK from Github. You can download [whole source](https://github.com/Tracely/Tracely-Unity-Android/archive/master.zip) or [just .unitypackage](https://github.com/Tracely/Tracely-Unity-Android/releases/download/0.12/Tracely_0.12_Unity_Android.unitypackage).

After you download this, while having desired project opened, open `Tracely_0.12_Unity_Android.unitypackage` file. Following screen should appear:

![Tracely Package Import](http://i61.tinypic.com/124y4vq.png)

Go on and press import. Now you have Tracely imported to your project. 

Next, navigate to your project files and find `TracelyManager.cs`
![Tracely Manager in project hierarchy](http://i59.tinypic.com/b5fsxt.png)

Found? Great. Now, create empty GameObject, rename it to TracelyManager and drag and drop just found script onto GameObject.

![Tracely GameObject](http://i57.tinypic.com/1z3ork8.png)

Last thing you need to do is fill APIKey variable in `TracelyManager` GameObject. Api Key can be found at `tracely.io/dashboard` in your game setting section.

That's all! Now you are ready to catch all your bugs and exceptions.
