# A Swift Start 
# To Your First iOS App 

---

# Hi! I'm Anne! 
## Who are you? 

^ Intro me
^ How many of you have any experience at all with Swift or iOS Development? 
^ Callout Ellen 

--- 

# Agenda 

- Intro to Swift, Xcode, and iOS Development 
- Start a new project 
- Make some SwiftUI components 
- Create a map, get permissions, interact with the map 
- Connect to an API, fetch some data, display it on screen 
- Next steps and extra credit 

--- 

# What's all this, then? 

^ We're going to be using the Swift programming language, which is the language apple first created, then open-sourced, for development on apple devices (mobile and desktop). It's a surprisingly beginner-friendly language with features like optionals and strong typing to help you as the developer. 
^ We're going to be using SwiftUI, apple's ui toolkit. It's declaritive, meaning instead of describing how you want your UI to look and behave, you declare what it is and what it does.  

---

# Hello World

![inline](createnewproject.png)

^ start new project in xcode

---

# Hello World 

![inline](newApp.png)


^ project type is app 

---

# Hello World 

![inline](nameItLoonr.png)

^ name the project Loonr
^ Find a niche, an untapped market 
^ Loonr, the app for werewolves! 

---

# Hello World 

- welcome to Xcode! 

^ Quick tour of Xcode and the base fresh architecture of an app 
^ Mention Previews 

---

# Baby's first UI 
### ContentView.swift

![inline](moonSFSymbol.png)

^ go ahead and change the system name of the image to "moon"
^ everything is views! explain what we've got on screen 
^ sfsymbols! it's cool, and it's a free way to get icons, etc. You can download it later
^ They are views, so we can modify them like views 
^ check it out in the Preview

---

# Baby's first UI
### ContentView.swift

![inline](newButton.png)

^ Go ahead and delete that Image, it's modifiers, and the hello world text 
^ We're going to make a button! 
^ In the autocomplete, you are looking for this one, Button(action:label)

---

# Baby's first UI
### ContentView.swift

![inline](newButton2.png)

^ You should end up with something like this 
^ Note the error message, it's all views 

---

# Baby's first UI
### ContentView.swift

![inline 75%](newButton3.png)


^ For now, just leave a comment (two slashes) for the action 
^ Add this text view, using the emoji for the map 
 
---

# Baby's first UI
### ContentView.swift

![inline 75%](newButton4.png)


^ Now, we've got ourselves a v-stack, which means we can have a stack of buttons! 
^ Make two more buttons 
 
---

# Check it out! 

![inline](firstRun.png)


^ Hit command-R to run, or if you like to click around, go to Product menu > Run 
^ This should launch the simulator 
^ Which is different from the Android emulator, words mean things 
^ If it worked, high five the person sitting next to you, if it didn't work, raise your hand and we'll sort it out

---

# These Buttons Suck
### ContentView.swift

![inline](buttonStyle1.png)

^ This button is kind of boring, though
^ Let's modify this button view with the following 
^ See it in the preview? looks cool, right? 
^ go ahead and add those modifiers to the other buttons and you will see...
^ three buttons that are different sizes. Hm. 

---

# These Buttons Suck
### ContentView.swift

![inline](buttonStyle7.png)

^ go ahead and add this like, underneath padding, to each of those modifier blocks 
^ explain about how order matterns, we're modifying successive views 
^ this line sets all the buttons to be equal width, essentially filling the vstack container

---

# This is a lot of repitition... 

## Surely there's a better way 

^ You are correct! We can create something called a ButtonStyle

---

# Button Styles 

![inline](buttonStyle2.png)

^ Apple offers some button styles automatically
^ If you want, delete the styling we just created and play around with these and see what they do in the preview 
^ these are great, but I liked our simple brown buttons. 

---

# Button Styles 

![inline](buttonStyle3.png)

^ Hit cmnd-n or file-new-file 
^ we're creating a swift file
^ protip? you almost always want a swift file

--- 

# Button Styles

![inline](buttonStyle4.png)

^ Let's call our new file LargeButtonStyle 
^ For views and things, it's convention to end your file name with what it is

---

# Button Styles
### LargeButtonStyle.swift 

![inline](buttonStyle5.png)

^ This is a lot of typing, let's talk through it 
^ Conforms to the protocol of buttonStyle 
^ you will need to implement this function, makeBody 
^ and we're going to apply all these modifiers to that configuration label 

---
# Side trip! 

## let's talk about protocols 

^ I've seen protocols described as recipes, or contracts. It's basically a way of saying, "this type object will have these certain properties and methods, even if they don't always look the same from object to object. 
^ Every pie dough recipe is going to ask for some kind of fat. Sometimes you can use butter and sometimes you use lard; sometimes that butter is store brand, sometimes it's kerrygold. Most of the time, the recipe leaves it up to you to decide which butter you are going to impliment.  

---

# Button Styles
### ContentView.swift

![inline](buttonStyle6.png)

^ Let's head back to our contentview and replace those big repetitive stacks of stuff with this one line 

---

# Pretty, But Useless 

![inline](handsomeAndUseless.jpg)

^ So far, these buttons, much like my cat Wobbles here, are very good looking but mostly useless 
^ Tell the mice story 

---

# Going places 

## Let's do some navigation! 

---

# Navigation

![inline](navigation1.png)

^ First, create three new files, called MapView, MeetView, and MoonView
^ Remember that's cmd-n or file-new-file and then select swift file 

---

# Navigation

![inline 50%](navigation2a.png)![inline 50%](navigation2b.png)![inline 50%](navigation2c.png)

^ Create a quick single hello world view in each of these files 
^ we're going to be navigating to these views from our buttons. I'm sure that's a big surprise. 

---

# Navigation: Modals
### ContentView.swift

![inline](navigation3.png)

^ There's a couple different ways to display a new screen
^ We can create a modal, a sheet that pops up and is swiped down to dismiss that floats over your current screen 
^ To do that, we need to first create this state variable, @State means that if this var changes at any point, redraw the view 

---

# Navigation: Modals
### ContentView.swift

![inline](navigation4.png)

^ then, replace the comment in the moon button to this
^ toggle just means, switch the boolean

---

# Navigation: Modals
### ContentView.swift

![inline](navigation5.png)

^ then, at the end of our Vstack, under that padding we set earlier, add this line 
^ this binds--that's what that dollarsign before the variable name denotes, the value of showingMoonSheet to the property isPresented. When it switches to true, we show the sheet 
^ You can test this in the simulator, or in previews, which is nice 

---

# Navigation: Modals
### ContentView.swift

![inline](navigation6a.png)
 
![inline](navigation6b.png)

![inline](navigation6c.png)

^ but! we have a couple different buttons and a couple three views. So we're going to need to repeat this process once more for the meet view 
^ give it a run, remember you can swipe down to dismiss the modal, and check it out 

--- 

# Navigation: Stack 
### ContentView.swift

![inline](navigation7.png)

^ cool, but what if we don't want a modal, what if we want something on the navigation stack
^ let me explain (explain)
^ to start, we're going to need to wrap our entire v-stack in a navigation view 
^ don't forget to add another squaket after the padding, I always forget that 

--- 

# Navigation: Stack 
# 🚮
![inline](navigation8.png)

^ I've got some bad news about this button. It turns out we don't need, or really even want a button for our navigation link

--- 

# Navigation: Stack 
### ContentView.swift

![inline](navigation9.png)

^ Replace that button with the following (explain)
^ can you tell I changed the order I intended to do this in? 

--- 

# Navigation: Stack 
## Aw, now it's ugly again

![inline](navigation10.png)

^ Unfortunately, we can't apply our button style to our Navigation link here 
^ so we'll have to recreate it directly onto the view 

--- 

# Navigation! 

## Extra Credit: 
github.com/northofnormal/ManySheetsDemo

^ so now you have two types of navigation styles, a modal and a stack and that's pretty fancy

^ There is a cleaner, more elegant way of handling multiple modals, or sheets on a single view that I decided not to get into today. But I do have a demo of that cleaner approach on my github if you want to check it out. 

--- 

# Stand and stretch 

^ gimmes, uppies, huggies 

--- 

# Mapping 
## the other navigation

^ we've got this map view with stuff...we should probs put a map on it, huh? 

--- 

# Mapping 
### MapView.swift

![inline](map1.png)

^ over in our mapview, add this line, importing MapKit, Apple's mapping API

---

# Wait, I forgot previews 

![inline](preview.png)

^ explain about previews, how to build 

--- 

# Mapping 
### MapView.swift

![inline](map2.png)

^ let's start by creating this region. It's a lot, and I'll talk through it, but I'll also paste this into the discord for our session if you want to copy and paste
^ @State private var region = MKCoordinateRegion(center: CLLocationCoordinate2D(latitude: 41.4562, longitude: 82.7117), span: MKCoordinateSpan(latitudeDelta: 0.5, longitudeDelta: 0.5)) 
^ create a region 
^ create a center (hey, that's us!) 
^ create a span (this is zoom level on the map, it runs from 0-1 and smaller numbers are further out levels of zoom, larger is closer zoom) 

--- 

# Mapping 
### MapView.swift
![inline](map3.png)

^ Now, delete the existing hello, map text in our view and add this 
^ Note that we're binding the region to our state variable, that means that if we change that state var, the map will update 
^ You'll notive that this init is depricated, but still working. don't worry about that for now. There's been some big changes in apple's mapping API lately. Keep an eye on WWDC 26 for more, I'm betting

--- 

# Mapping 
## Where am I? 

^ We've hard coded our location for now, but what we want is our user's location, updated as they move around. Werewolves are everywhere, not just in Sandusky 
^ to do that, we need to get permission. 

--- 

# Mapping 

## Meet the Info.plist

![inline](permission1.png)


^ where all kinds of fun things are stored, like permissions for knowing the user's location 
^ Click on this guy in the lefthand sidebar, your project icon 

--- 

# Mapping 

![inline](permission2.png)

^ That takes you to a screen that looks like this, and we want to select that Info guy right up there 
^ Then hover over any of those options, like "Bundle Version String(short)" and you should see two little round buttons, a + and a - 
^ Apologies, but I could not get a screenshot of this 
^ click on the plus, and you will get a new line on this list 

--- 

# Mapping 

![inline](permission3.png)

^ Start typing "Privacy" and it should filter to the privacy options, and we are looking for "Location When In Use Permission"
^ Don't be evil

--- 

# Mapping 

![inline](permission4.png)

^ Type in the next column the reason you want permission to track the user's location 
^ You know that apple pop up that asks for permission and explains why we need it? that's this text, so think about your user and make a compelling BUT BRIEF case 

--- 

# Mapping 
### LocationManager.swift
![inline](map4.png)

^ Next, we're going to create a Core Location Manager, so create a new file, cmd-n or file-new-file 
^ And call it LocationManager 

--- 

# Mapping 
### LocationManager.swift

![inline](map5.png)

^ import Core Location

--- 

# Mapping 
### LocationManager.swift

![inline](map6.png)

^ create a class, and we need it to conform to a couple protocols 
^ quick explanation of structs vs classes 
^ explain what and why 

--- 

# Mapping 
### LocationManager.swift 

![inline](map7.png)

^ it's going to have a locationManager property of type locationManger 
^ it's going to have a published property for region
^ explain the singleton/shared instance 
^ now, let's initialize some stuff. We'll need an override init bc...reasons. Find this out. 
^ we'll want to do all this stuff 

--- 

# Mapping 
### LocationManager.swift

![inline](map8.png)

^ and we will want to implement the didUpdateLocations function. This will track the user's location as it changes and update that region var we implemented earlier
^ if you start typing didUpdateLocations, you should get this autocomplete 

--- 

# Mapping 
### LocationManager.swift

![inline](map9.png)

^ explain what this line is doing with map and the $0. Syntax, etc

--- 

# Mapping 
### MapView.swift

![inline](map10.png)

### 😳 Edit: `LocationManager.shared` 
 
^ let's go back to our map view and implement all this 
^ first, let's make a stateobject for our manager 
^ we can now get rid of this guy

--- 

# Mapping 
### MapView.swift

![inline](map11.png)

^ and update our region
^ you may see some things happening over in your preview 
^ also, suddenly many of you will be in San Jose, which might seem weird. Explain

--- 

# Mapping 
### MapView.swift
![inline](map12.png)

### 😳 Edit: `$manager.shared.region` 

^ now we're going to clean up this deprecated map initializer. Apple made some big changes to the MapKit api in the last couple years, so let's talk about them and how the effect us. 
^ first of all, coordinate region has been replaced with camera position, we need to create a state variable for our camera position

--- 

# Mapping 
### MapView.swift

![inline](map13.png)

^ then we're going to delete our old map initializer, and initialize a new map, with our position
^ maps now take a new thing in Swiftui, the Result Builder
^ result builders allow us to create a new value step by step by passing in a sequence of our choosing
^ and we're going to style this up a little
^ weirdly, we don't have borders anymore. We have overlays. This screws me up constantly

--- 

# Mapping 
## No, seriously, where am I?
### LocationManager.swift
![inline](map15.png)

 😳 Edit: there should be a shared instance property here  

^ let's add our location to the map, that little blue dot that tracks your location 
^ go back over to the locationManager and add a property for authorization 

--- 

# Side Trip! 
## Optionals 

^ Let's talk optionals 
^ explain optionals

--- 

# Mapping 
### LocationManager.swift
![inline](map17.png)

^ we're going to want to track our permissions, this is exactly the kind of thing Apple wants to make super sure we are being careful with 
^ so we're implementing another of these protocol methods, didChangeLocaitonStatus
^ start typing didChangelocation... and the autocomplete should give you this 

--- 

# Mapping 
### LocationManager.swift
![inline](map18.png)

^ just add this line, the CLLocationManager instance we created tracks the user's response to that prompt 

--- 

# Mapping 
### MapView.swift
![inline](map19.png)

^ now, let's head back to MapView and finish this off
^ in this result builder bit of the map, add the following check for permission and show the user annotation 

---

# Mapping 
### MapView.swift

![inline](map20.png)

^ also, let's update the camera position to user position, with a fallback of automatic. This helps with the zoom level. 
^ let's make this map look a little prettier. 
^ let's add a some rounded corners, a border (on overlay, technically), and some padding 
^ and let's also add some little helpful tools to the map, like a scale and a compass 
^ build and run and use option + mouse to rotate or zoom 

--- 

# Advanced Mapping 
## Drop a pin

^ From what I understand, a big problem in werewolf life is where you left your pants. The moon is coming up and you either have to fold your clothes nicely somewhere or burst out of them in a furry mess 
^ But then you go run, chase rabbits, maybe your own tail, howl at the moon, follow a an interesting scent trail, next this you know, it's morning and you need to get back to your pants.
^  Let's enable our map to accept a long press gesture to mark where you are leaving your pants. 

--- 

# Advanced Mapping 

![inline](map21.png)

^ let's make a new file, cmd-n or file-new-file
^ Call it pinned location

---
 
# Advanced Mapping 
### PinnedLocation.swift
 
 ![inline](map22.png)
 
^ Import core location
^ create a struct, conforming to Identifiable, 
^ the give an id (explain UUID)
^ and a coordinate 

---
 
# Advanced Mapping 
### MapView.swift
 
![inline](map23.png)
 
^ let's go back to Mapview.swift and import corelocation
 
---
 
# Advanced Mapping 
### MapView.swift
 
![inline](map24.png)

^ and we will need to wrap our map in a map reader, this will help us convert the tap gesture to a location on the map 

---
 
# Advanced Mapping 
### MapView.swift
 
![inline](map25.png)

^ we're going to add two properties to our view, an empty array of pinned locations and a temporary location coordinate set 

---
 
# Advanced Mapping 
### MapView.swift
 
![inline](map26.png)

^ then we're going to add selection to our map initializer 

---
 
# Advanced Mapping 
### MapView.swift
 
![inline](map27.png)

^ then we add a neat feature for looping in swiftui, the ForEach block 
^ talk about Foreachs and id's 
^ this is in case we're in a hurry and drop our socks somewhere, our pants somewhere, etc.

---
 
# Advanced Mapping 
### MapView.swift
 
![inline](map28.png)

^ and now we're going to attach a gesture to the map, and this is a lot so let me talk through what's going on here
^ talk through what's going on here 
^ At this point, you should build and run and be able to just click on the map on the simnulator to drop a pin, or a series of pins 
^ If that worked, high five the person sitting next to you!  

--- 

# Take a break
## you did a lot! 

^ okay, that was a lot, we build a new app, did some swiftui, made our own custom buttonstyle, created a map, got user permission, made a location manager, learned about optionals and protocols, and implemented some interaction on our map! Round of applause for yourself 
^ let's take 15 (or 10? I dunno) to do bio breaks, stretch our legs, whatnot, see you back here at (time)  

--- 

# Swift Concurrency 

### Structured concurrency for fun and profit. Mostly profit.

^ It's how we can write asynchronous and parallel code in a safe and structured way 
^ it relys on features like, async/await, Tasks which encapsulate bits of asynchronous code, and Actors which manage tasks. We aren't going to get deep into Actors today, which is kind of a bummer, but I can't teach you everything. As much as I want to. Maybe next year we'll do a deep dive into Swift concurrency, if I can come up with the right project. 
^ OR MAYBE YOU CAN DO IT!   

---  

## stormglass.io 

^ let's met our api, shall we? everybody go to stormglass.io and register for a free api key 
^ apologies that this wasn't in the prereqs, but I changed our API at the last minute when I realized that other one wanted your credit card info even for the free level 

---

# Data Models 
### MoonData.swift 

![inline](api1.png)

^ let's make a new file, cmd-n or f-n-f

---

# Data Models 
### MoonData.swift 

![inline](api2.png)

^ we're going to create a struct 
^ everything's a struct unless you've got a reason (inheritence, persistence, etc)
^ we're going to conform to codable, which is another protocol 

---

# Data Models  

![inline](api3.png)

^ let's take a look at the data structure the api is going to give us, and pull out the stuff we want. 
^ it looks like we want moonrise, moonset, and that currentMoonPhase, which a little nested. 
^ That's fine, we can work with that 

---

# Data Models 
### MoonData.swift 

![inline](api4.png) 

^ let's add these properties to our struct 

---

# Data Models 
### MoonData.swift 

![inline](api5.png)

^ now we need to work with some coding kets 
^ coding keys are how swift compiler automatically matches the json keys to the data model properties 
^ when they keys aren't a 1:1 match with the model's properies, we need to define the coding keys manually. What we're doing here is setting some coding keys so we can decode our nested data into a single, flat struct 

---

# Data Models 
### MoonData.swift 

![inline](api6.png) 

^ here in the initializer is where that flattening magic happens. 
^ we're going to decode a bunch of containers, then extract the stuff we need from that, then assign each bit directly 

---

# Data Models 
# This is next level stuff 

^ to be clear, I threw a difficult example at you kind of on purpose 
^ part of my motivation is to give you bunch of code that you can refer back to in the future 
^ under normal circumstances, with json that is structured the way you want it to be, you don't need any of these coding keys, you can just conform a struct to codable and carry on with your bad self 

---

# API  

![inline](api7.png)

^ so let's create a layer that will handle our networking calls 
^ new file, you know the drill nowo 

---

# API 
### MoonAPI.swift 

![inline](api8.png)

^ let's create a struct MoonAPI and framework for a fetch method
^ talk about what async is doing here
^ this throw keyword here, what's up with that? 
^ swift throwing functions are functions that allow for explicit error handling. Basically, it lets both us and the compiler know that this method could error, and that we'll need to handle that somehow
^ and handle it we well, in the future, be patient 

---

# API 
### MoonAPI.swift 

![inline](api9.png)

^ oof, here's a lot, let's break this down 
^ break this down
^ wax poetical about guard statements 

---

# A Word on Security 
### Don't...do this 

^ do not hard-code your api key into your code. Don't do that. 

--- 

# Extra Credit 
### nshipster.com/secrets/

^ this is an excellent article on the various ways to handle secrets like API keys and tokens 
^ again, cut for time 

---

# API 
### MoonView.swift 

![inline](api10a.png)

^ Let's head over to the moonview and add a locationManager

### 😳 Edit: `LocationManager.shared` 

---

# API 
### MoonView.swift 

![inline](api10b.png)

^ Let's head over to the moonview and add this .onAppear modifier
^ it does what it says on the tin, runs code when the view appears on the screen 

---

# Who are you, now?  
### MoonView.swift 

![inline](api11.png)

^ So, remember when we talked about async/await and marked our function async? 
^ things that are async need to be async all the way down
^ which can cause a problem because you can't async all the tings

---

# API 
### MoonView.swift 

![inline](api12.png)

^ to clean up this and a couple other errors, we're going to wrap this function call in a Task, like this 
^ and we're going to add this try/await pair 
^ remember our throwing functions? we call those with this try keyword that let's the compiler and us know that this function can fail, and the result will be optional

--- 

# Let's talk about View Models 

^ why would we want one? 
^ not strictly necessary 
^ but cleaner, and very common  

--- 

# View Models 
![inline](viewModel1.png)

^ you know the drill by now, cmd-n or fnf, call it moon view model 

---

# View Models 
### MoonViewModel.swift 

![inline](viewModel2.png)

^ we're going to create a class this time 
^ explain why 
^ and we're going to conform to a protocol called ObservableObject 
^ why 

---

# View Models 
### MoonViewModel.swift 

![inline](viewModel3.png)

^ we're going to move some stuff over from the view to the view model--like that fetch method. Fetching things isn't really the view's job, or shouldn't be at least 
^ we're going to create a variable to hold the data we get back from the fetch 
^ and we can just copy/paste the guyts from the moon view over there 

---

# View Models 
### MoonView.swift 

![inline](viewModel4.png)

^ over in moonView, we're going to leverage our new view Model to do a couple things. First of all, replace the guys of an appear with this 

---

# View Models 
### MoonView.swift 

![inline](viewModel5.png)

^ now, let's add some ui up in here 
^ we're going to start with a VStack--notice that we can add spacing here, so there's a set amount of space between our Text views 
^  Also, let's talk about how optionals and state objects can team up to give us something very cool for free (talk about that "Loading...")
^ the fancy term is nil coalescing 

---

# Pop Quiz Hotshot  

^ can anyone see a problem here right away? This is a trick question, it's hard to spot 
^ go ahead and run this and see what happens 
^ sort out problems 

--- 

# EW 

![inline](ew.png)

--- 

# Date Formatting 
### MoonViewModel.swift 

![inline](dateFormatting.png)

^ Luckily, apple gives us some date formatting for free-ish
^ explain if let vs guard  

---

# View Models 
### MoonView.swift 

![inline](viewModel6.png)

^ since it's now returning an optional string, we need to handle that optional 
^ explain 

---

# More Fun With UI  

![inline](sfMoonSymbols.png)

^ remember I mentioned sfsymbols? there's an app you can download that documents them and gives you some info on how to make them multicolored, or animated, or whatever 
^ but you don't need it to use them
^ and they have, handily, all the phases of the moon! 
^ but their names don't exactly match the strings we are getting back from the API, do they? 

---
# More Fun With UI  
### MoonViewModel.swift 

![inline](viewModel7.png)

^ we could do some string matching, but that's fragile and gross 
^ but notice this cool pattern we have going

---

# More Fun With UI  
### MoonViewModel.swift 
![inline](viewModel8.png)

^ let's see if we can work with that

--- 

# More Fun With UI  
### MoonView.swift 
![inline](viewModel9.png)

^ let's see if we can work with that
^ symbols work like fonts, so let's give this one a nice big font size '

--- 
# YOU DID IT 

^ again, take a moment to high five your neighbor. We did a lot today, and learned a lot of new things. My goal was to give you a template you could look back on and refer to, knowing you did this once. 

--- 

## Keep going! 

100 days of swift & 100 days of swift ui
hackingWithSwift.com 
 
A Vanderlee's Swift Concerrency Course 
courses.avanderlee.com/ 

Sean Allen's videos
youtube.com/c/SeanAllen 

Contact Me: northofnormal@gmail.com 

--- 

### How did I do? 

![inline](feedback.png)

^ feedback, boop the dude 
^ See you tomorrow at Teeny Little Super Guys, building widgets and whatnot. 
^ I've got prizes! 









