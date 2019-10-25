Todos
1. Put trace back in sentry object (using rlang::call_back() and/or ASW code)
2. Extract error/warning message from call back object (we already got it working with another method in error, but it doesn't work for warning, better to make it universally working within capture_exception)
3. Update capture_error() and capture_warning()
4. Write initialize sentry method which builds sentry object and sets handlers
5. Write method to set tags
6. Find method for overriding messages