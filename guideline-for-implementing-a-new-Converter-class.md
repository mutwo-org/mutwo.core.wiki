when writing a new converter class one shall consider:

1. A converter class should only have one public method: ``convert``. Any necessary settings have to be passed during initialization. In this way it easier and more convincing for any user to understand any new converter class. 