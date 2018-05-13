## Options provided for the SnackbarDisplay constructor :

***Note : The standard method needs to be called after the view is created.***

- Set the parent view for the Toast

    ```java
    .standard(View parentView)
    ```

    **Parameters :**
    - `parentView` : View
        => Set the Parent View for the Snackbar to be displayed

    **Returns :**
    - `SnackbarDisplay`

    **Exceptions possible later if not called :**
    - `RequirementsNotMetException` : if the `parentView` is not set
    - `GeneralException` : if the `parentView` was passed to the SnackbarDisplay before it was created

    ---

- Set the parent view and the message for the Toast

    ```java
    .standard(View parentView, String message)
    ```

    **Parameters :**
    - `parentView` : View
        => Set the Parent View for the Snackbar to be displayed

    - `message` : String
        => Set the message to be displayed in the Snackbar

    **Returns :**
    - `SnackbarDisplay`

    **Exceptions possible later if not called :**
    - `RequirementsNotMetException` : if the `parentView` is not set
    - `GeneralException` : if the `parentView` was passed to the SnackbarDisplay before it was created