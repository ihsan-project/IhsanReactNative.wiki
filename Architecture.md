## React Native

[React Native](https://reactnative.dev/) can produce applications that cover the entire mobile market by building for both iOS and Android. It's been in the industry for a while and has been a vetted stable platform that competes well with the native counterparts. 

It's a difficult decision to make between using native Kotlin/Swift and React Native. Here are some things to help you see if React Native is the right solution for you:
- Does the app need to do complex UX? Like maps or video editing, etc. If so, then native might be the way to go since you'll have to go native for those things anyway.
- Does the app need to behave optimally visually? If so, then native is still the best UI experience, but the difference is so minor that only professional designers and developers can tell. And even then, a React Native app can fool you for a while.
- Don't want to mess with build systems. This is explained more in the Build section below.

So you see, the reasons for not using React Native are little, and the gaps are becoming smaller as the framework keeps maturing.

React Native shines when you:
- Need to build a lot of screens. Javascript and React make building out screens and navigation much easier than native coding. This is not as true for Android. Android's UI system is similar to HTML (but uses XML) so you can build screens in Android very fast too.
- Have limited developers. Having a single language (Javascript/Typescript) between all your applications (backend, mobile, web) makes it possible for a person to create an entire software system by themselves.

## TypeScript

Naked javascript is fine for web development. The language and the browser take care of a lot of computer science stuff behind the scenes, and so developers don't have to worry so much about:
- types
- memory
- threads

When one of those things is still violated by the developer, the browser hides the mistake behind the developer console and does its best to load and render the page. But when a similar mistake is made on a mobile application, it's a little harder to recover, and the mobile operating system isn't as nice to your application. It doesn't have unlimited memory and time like a browser does on a PC, so it will kill the application rather than deal with a bad actor on the system.

[Typescript](https://www.typescriptlang.org/) helps shore up Javascripts biggest hole: type integrity, which is essential for proper memory management on an [embedded system](https://en.wikipedia.org/wiki/Embedded_system). It does add a significant more overhead and boilerplate to the codebase, but we've had experience in React Native applications without type checking, it was not good. It becomes an essential need once the crashes start to happen and it becomes a nightmare to debug.

## Redux

In any front-end application, one of the biggest problems to solve is called [data binding](https://en.wikipedia.org/wiki/Data_binding). Code becomes spaghetti and hard to maintain really quickly without a data-binding framework. 

React comes built-in with a data binding system that is much more useful than what comes standard with any of the Android or iOS dev frameworks. React has states for local component properties, that when updated, will re-render the objects on the screen. And each of these components can inherit props that will also re-render the objects when changed.

So the introduction of Redux is often not necessary, especially in small/simple applications. Ihsan decided to include Redux in this bootstrap because Redux becomes helpful when the application grows in size. And you can't ever foretell where an app will end up, so including it early on won't hurt. Just don't use it if you don't need to, but you will find that Redux does solve some unique situations that crops up even in small apps.

Redux takes the React state/props system and attaches a global "store" to your application system that can also trigger re-renders when changed. You can attach components to this store with a `connect()` function, and that component will automatically inherit all the key-values in the Redux store as part of its props. And it, or some other component, can issue changes to this store and all the connected components will be re-rendered.

You can maybe see that this will cause some problems:
- What if I don't want every component to be re-rendered if they don't care about the particular property being updated?
- Isn't this introducing more potential for spaghetti code, with two different systems that cause re-renders?

There are ways built into React and Redux to solve the first problem, but the second one requires a convention rather than another configuration to add to the system. The convention that most React/Redux developers take is to not have states and make everything a prop. This does mean that you're adding properties in the global store for particular components that no other component might care about, but the benefit is that there is no spaghetti code regarding what causes re-renders of a component.

## Eslint + Prettier
One of the biggest problems that decreases coding efficiency is trying to understand what code written by another engineer is doing. This becomes even more difficult when the formatting of the code isn't great. 

On top of that, different engineers have different opinions when it comes to how code should be formatted. Should you use semicolons? How about trailing commas? How many characters per line is too much? Taking the time out to consciously make these decisions slows engineers down from actually developing meaningful code. 
What if you don't want to make all of the decisions yourself? You can use presets that are basically industry standards. Some really common presets include Airbnb, Google, and Facebook.

In comes `eslint` and `prettier`. These are `Node.js` libraries that allow engineers to make a conscious decision once on how they want the code to be formatted. After that, everything is formatted automatically via a `npm`/`yarn` script, or on file save using a VSCode extension.

In the end, formatting rules like `eslint` and `prettier` don't only help make code more readable. They also help prevent really silly bugs that are common in JavaScript, like using a variable before it's defined, changing the value of a `const` variable, and more.

## Build

An iOS developer builds a relationship with XCode over time and they become best buddies. Same with an Android developer and Android Studio. There are many automation and tips built into these IDEs that hide some very complex, and hence fragile, build processes to get your code securely running on an embedded mobile device.

React Native CLI does its best, and it's improving, but it's still "only" a Command Line Interface, and it can't run background processes that check for updates for your Gradle system, or automatically create certificates for you in your Apple Developer account.

There are competitors to the React Native CLI, such as [Expo](https://expo.io/). We chose to remain with the native CLI solution to reduce how many external systems we introduce to the bootstrap. 

Here are some reasons why we chose to use the React Native CLI over Expo:
- Expo provides a great development experience, however...
- Expo adds a lot of extra bloat to a framework that already isn't as efficient as native development
- Not all React Native Libraries are compatible with Expo

We'll let you decide which build system you'll use, but the Ihsan Software System will be optimized to use the React Native CLI for CI/CD of the apps.

## GitHub Actions
GitHub provides a way to automate any sort of action that occurs on the repository for free using GitHub Actions. 
Actions include staring the repo, creating an issue, adding a new egineer to the team, creating a branch, pushing code to a specific branch, creating a release, etc.
You can define a `yaml` file that will listen to these sorts of actions, and then perform a list of steps defined in the job. These files should live in a specific directory of the repository: `.github/workflows/**.yaml`.

We are currently using GitHub Actions for CI: Continuous Integration.
When an engineer creates a pull request into the main branch, an automated job will kick off. This job currently checks the incoming pull request for any lint errors (formatting), and if all existing unit tests still pass. 
The result of this job is output in the pull request, so any engineers who are reviewing the incoming pull request can refer to the result of the automated process in their decision to approve the request.

Beware, just because there aren't any lint errors or broken unit tests doesn't necessarily mean the code is free of any bugs. The result of the automated processes should be used to help make the approval decision, it shouldn't be used as a source of truth.