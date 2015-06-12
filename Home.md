#Spring IT System.Clock

We build this a few years ago with the frustration of not having a easy to use and easy to test DateTime.

### Basis usage

The basis usage of Clock

```C#
var currentDateTime = Clock.Now;
var currentDate = Clock.Today;
var yesterday = Clock.Yesterday;
var tomorrow = Clock.Tomorrow;
```

### DateTime Extension

There are some basic extension methods for the DateTime 

### How do use Clock in test


Basis test that asserts that today is today :smile: 

```C#
Clock.DateTimeProvider = () => new DateTime(2014, 1, 1, 12, 0, 0);

var expected = new DateTime(2014, 1, 1, 0, 0, 0);

Clock.Today.Should().Be(expected);
```

