**Setting the environment using `with...` methods for the DoubleBackPress constructor**

- <a name="withDoublePressDuration"></a>Set the duration within which the second back press needs to occur to be considered a Double Back Press.

     **REQUIRED**

     ```java
    .withDoublePressDuration(int doublePressDuration)
    ```

     **Parameters :**
    - `doublePressDuration` : int \<milli seconds\>
        => timeout period, within which the back press should occur again to be counted as a DoubleBackPress

     **Returns :**
    - `DoubleBackPress`

     **Exceptions possible later if not called :**
    - `RequirementsNotMetException` : if the `doublePressDuration` is not set

     ---

 - <a name="withDoubleBackPressAction"></a>Set the action to be performed after the DoubleBackPress occurs.

     **REQUIRED**

     ```java
    .withDoubleBackPressAction(DoubleBackPressAction doubleBackPressAction)
    ```

     **Parameters :**
    - `doubleBackPressAction` : DoubleBackPressAction
        => The action that should be performed after DoubleBackPress

     **Returns :**
    - `DoubleBackPress`

     **Exceptions possible later if not called :**
    - `RequirementsNotMetException` : if the `doubleBackPressAction` is not set

     ---

 - <a name="withFirstBackPressAction"></a>Set the action to be performed after the first back press occurs, before the second back press.

     **OPTIONAL**

     ```java
    .withFirstBackPressAction(FirstBackPressAction firstBackPressAction)
    ```

     **Parameters :**
    - `firstBackPressAction` : FirstBackPressAction
        => The action that should be performed after the first back button click, before the second back press.

     **Returns :**
    - `DoubleBackPress`