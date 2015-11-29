# Class and Function descriptions

We like to have a well documented code with the quick help functionality of XCode. Therefore every class and function should have a description in the following format.

    /**
    Sends an API request to 4sq for venues around a given location with an optional text search
    
    :param: location    A CLLocation for the user's current location
    :param: query       An optional search query
    :param: completion  A closure which is called with venues, an array of FoursquareVenue objects
    
    :returns: No return value
    */