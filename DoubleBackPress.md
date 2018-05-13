**Setup DoubleBackPress**

```java
DoubleBackPress doubleBackPress = new DoubleBackPress()
            .withDoublePressDuration(...)           //required
            .withDoubleBackPressAction(...)         //required
            .withFirstBackPressAction(...);         //optional
```

 or

 ```java
DoubleBackPress doubleBackPress = new DoubleBackPress(doublePressDuration, doubleBackPressAction)   //required
            .withFirstBackPressAction(...);                                                         //optional
```

 or

```java
DoubleBackPress doubleBackPress = new DoubleBackPress();
doubleBackPress.set...(...);                       //setter methods
```

 <a name="onBackPressed"></a>**Assign the behaviour of the DoubleBackPress as the desired behaviour upon back button click.**

 ```java
@Override
public void onBackPressed() {
    doubleBackPress.onBackPressed();
}
```