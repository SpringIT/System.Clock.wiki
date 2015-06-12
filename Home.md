#Spring IT System.Clock

We build this a few years ago with the frustration of not having a easy to use and easy to test DateTime.

### Basis usage

The basis usage of Clock

```C#

var currentDateTime = Clock.Now; //with time component
var currentDate = Clock.Today; //with date component only time will be 00:00:00
var yesterday = Clock.Yesterday; //with date component only time will be 00:00:00
var tomorrow = Clock.Tomorrow; //with date component only time will be 00:00:00
var ticks = Clock.Ticks; //with date component only time will be 00:00:00
```

### DateTime Extension

There are some basic extension methods for the DateTime 

```C#
//Let's assume its 2015-1-15 17:00:00 
var startOfDay = Clock.Now.StartOfDay(); //returns 2015-1-15 00:00:00
var endOfTheDay = Clock.Now.StartOfDay(); //returns 2015-1-15 23:59:59

var startOfDay= Clock.Now.StartOfDay(); //returns 2015-1-1 00:00:00
var endOfMonth = Clock.Now.EndOfMonth(); //returns 2015-1-31 23:59:59
```

### Test methods

In a unit test you want to be able to fix clock to a certain date. You can do this be providing a lambda expression to the `Clock.DateTimeProvider` method

```C#
Clock.DateTimeProvider = () => new DateTime(2014, 1, 1, 0, 0, 0);
```

In the tear down of your test you can reset te clock again back to normal operation mode

```C#
Clock.Reset();
```


### Test examples
```C#
Clock.DateTimeProvider = () => new DateTime(2014, 1, 1, 12, 0, 0);

var expected = new DateTime(2014, 1, 1, 0, 0, 0);
Clock.Today.Should().Be(expected);
```
