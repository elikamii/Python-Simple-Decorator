def my_decorator(func):
    """A simple decorator function."""
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper

# Apply the decorator to the function below using the '@' syntax
@my_decorator
def say_hello():
    print("Hello from the original function!")

# Call the decorated function
say_hello()Implement basic function decorator example
