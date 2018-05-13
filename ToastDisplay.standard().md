## Options provided for the ToastDisplay constructor

- Set the context for the Toast

     ```java
    .standard(Context context)
    ```

     **Parameters :**
    - `context` : Context
        => Set the Context for the Toast to be displayed

     **Returns :**
    - `ToastDisplay`

     **Exceptions possible later if not called :**
    - `RequirementsNotMetException` : if the `context` is not set

     ---

 - Set the context and the message for the Toast

     ```java
    .standard(Context context, String message)
    ```

     **Parameters :**
    - `context` : Context
        => Set the Context for the Toast to be displayed

     - `message` : String
        => Set the message to be displayed in the Toast

     **Returns :**
    - `ToastDisplay`

     **Exceptions possible later if not called :**
    - `RequirementsNotMetException` : if the `context` is not set