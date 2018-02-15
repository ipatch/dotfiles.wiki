# A collection of notes written by me while developing KegCop

## Definitions
* Objective-C - a collection of syntactic extensions to the _C_ programming language to add objects.
* Application Life Cycle - main() → UIApplicationMain() → UIApplication Object → event loop _listening to user input_
* Protocol - is a set methods an object agrees to implement.

## Fun Facts
* Objective-C is a dynamically linked language.
* There are over 3000 methods and more than 200 classes available in iOS.
* XIB is pronounced _zib_
* NSObject - the root class of the entire class hierarchy
* **.mm** - denotes an Objective-C++ file.

## Useful Links
* [StackOverflow - multiple views contained within XIB](https://stackoverflow.com/q/765521/708807)
* [objectivec2swift.com - convert objc to swift](https://objectivec2swift.com/#/converter/)
* [YouTube - Creating a Cydia repository](https://www.youtube.com/watch?v=9eHKvCqBDBQ)
* [StackOverflow - QnA - Delegation](https://stackoverflow.com/a/22238687/708807)

## Code Examples

<details>
<summary>Hello, World! - Objective-C</summary>
<pre>
#include <stdio.h>

int main(int argc, char *argv[])
{
    printf(“hello, world\n”);
    return 0;
}
</pre>
</details>
<details>
<summary>Hello, World! - C++</summary>
<pre>
#include <iostream>
int main()
{
    std::cout << “Hello, world!\n”;
}
</pre>
</details>
<details>
<summary>Hello, World! - Java</summary>
<pre>
public class Hello {
    public static void main(String[] args) {
        System.out.println(“Hello, world!”);
    }
}
</pre>
</details>

## Comparing Objective-C message sending to other OO languages
* C++: someObject->doSomething();
* Java: someObject.doSomething();
* Objective-C: [someObject doSomething];

## Methods and messages
To call a method in Objective-C
```objc
[myObject someMethod];
```
To pass arguments
```objc
[myObject someMethod:arg];
```

## Managing the build version of iOS app
Useful commands with working the build version of an app
```fish
agvtool
agvtool what-version
agvtool bump -all
```
To change the marketing version
```fish
agvtool new marketing-version <0.4.2>
```


## Xcode keyboard shortcuts
* To switch between the .h / .m files or counterparts of a class using Xcode<br />
<kbd>ctrl</kbd>+<kbd>⌘</kbd>+<kbd>↑</kbd>
* To toggle the _navigator_ pane of Xcode<br />
<kbd>⌘</kbd>+<kbd>0</kbd>
* To show the assistant editor
<kbd>⌘</kbd>+<kbd>option</kbd>+<kbd>enter</kbd>
* To hide the assistant editor
<kbd>⌘</kbd>+<kbd>enter</kbd>
* To highlight / show the current file open in editor via the navigator pane
<kbd>⌘</kbd>+<kbd>shift</kbd>+<kbd>j</kbd>
* To toggle the utilities pane
<kbd>⌘</kbd>+<kbd>option</kbd>+<kbd>0</kbd>
* To launch the **open quickly** input
<kbd>⌘</kbd>+<kbd>shift</kbd>+<kbd>o</kbd>
