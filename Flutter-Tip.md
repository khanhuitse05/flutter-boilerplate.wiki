# Some helpful may don't know or easy forgot 

### IntrinsicHeight, IntrinsicWidth
[IntrinsicHeight](https://api.flutter.dev/flutter/widgets/IntrinsicHeight-class.html)
This class is useful, for example, when the unlimited height is available and you would like a child that would otherwise attempt to expand infinitely to instead size itself to a more reasonable height.

### mainAxisSize: MainAxisSize.min
Using for**Column**, **Row**: This value controls whether to maximize or minimize the amount of free space, subject to the incoming layout constraints.

### Await for sec
```await Future.delayed(new Duration(seconds: 3));```

### Wait for first build
```WidgetsBinding.instance.addPostFrameCallback((callback) async {});```

### Using minWidth, maxHeight and more constraints
```
Container(
  constraints: BoxConstraints(
   // play here
  ),
  child: ...
```

### SafeArea padding
Sometimes you just want to know the height of the notch or swipe control at the bottom

```
MediaQuery.of(context).padding.top
MediaQuery.of(context).padding.bottom
```

### How would you execute code only in debug mode?
```
import 'package:flutter/foundation.dart' as Foundation;   

... 
if (Foundation.kReleaseMode){ // is Release Mode ??  
    print('release mode');  
} else {  
    print('debug mode');  
} 
```
