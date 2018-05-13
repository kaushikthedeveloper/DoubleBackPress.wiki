## Create object of `DoubleBackPressAction`

Passed in :

 ```java
.withDoubleBackPressAction(DoubleBackPressAction)
```

 Override the `actionCall()` method when creating the Object. This method is called when the second back press occurs.

 Below is an example where after the DoubleBackPress, the Activity calls its original `onBackPressed()` method.

 ```java
DoubleBackPressAction doubleBackPressAction = new DoubleBackPressAction() {
    @Override
    public void actionCall() {
        ExampleActivity.super.onBackPressed();
    }
};
```