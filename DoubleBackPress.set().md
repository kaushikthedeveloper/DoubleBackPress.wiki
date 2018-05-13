**Setting the environment using `set...` methods for the DoubleBackPress object**

- <a name="setDoublePressDuration"></a>Set the duration within which the second back press needs to occur to be considered a Double Back Press.

     **REQUIRED**

     ```java
    .setDoublePressDuration(int doublePressDuration)
    ```

     **Parameters :**
    - `doublePressDuration` : int
        => msec duration period, within which the back press should occur again to be counted as a DoubleBackPress

     **Returns :**
    - `void`

     **Exceptions possible later if not called :**
    - `RequirementsNotMetException` : if the `doublePressDuration` is not set

     ---

 - <a name="setDoubleBackPressAction"></a>Set the action to be performed after the DoubleBackPress occurs.

     **REQUIRED**

     ```java
    .setDoubleBackPressAction(DoubleBackPressAction doubleBackPressAction)
    ```

     **Parameters :**
    - `doubleBackPressAction` : DoubleBackPressAction
        => The action that should be performed after DoubleBackPress

     **Returns :**
    - `void`

     **Exceptions possible later if not called :**
    - `RequirementsNotMetException` : if the `doubleBackPressAction` is not set

     ---

 - <a name="setFirstBackPressAction"></a>Set the action to be performed after the first back press occurs, before the second back press.

     **OPTIONAL**

     ```java
    .setFirstBackPressAction(FirstBackPressAction firstBackPressAction)
    ```

     **Parameters :**
    - `firstBackPressAction` : FirstBackPressAction
        => The action that should be performed after the first back button click, before the second back press.

     **Returns :**
    - `void`