Because of declarativeness, there are things that cannot be solved with one-time events/intents/actions.

A simple example:
There is an input field, we do validation for it.

1. With imperative UI, for each update of UI state, if there was an error, we would set an error in the input field. Then in doOnTextChanged we would remove it until the next check.
2. In declarative UI, this will not work. When updating UI state, we don't set an error, we only say whether it exists or not. And it is there even after onValueChange, because no one has removed it from UI state.

Therefore, you will have to call the UI state update in onValueChange so that the error is temporarily removed until the next check. And this is the additional code in ViewModel