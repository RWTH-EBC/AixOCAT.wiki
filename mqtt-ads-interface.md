    A class used to create an mqtt and ads instance to manage transferring 
    data between them

    Attributes
    ----------
    mqtt : mqtt class object
        an instance of the mqtt class which covers generating an mqtt client 
        object, establishing the connection to a broker and handling publishing 
        and receiving messages from and to a broker.
    ads : ads class object
        an instance of the ads class which covers generating a plc object, 
        opening the port connection to the plc and handling reading and writing 
        of variables from and to the plc application.

    Methods
    -------
    connect_mqtt(mqtt_host='localhost', mqtt_port=1883, mqtt_keepalive=60, 
                 mqtt_user=None, mqtt_pass=None, credentials_env=None, aedifion=False)
        Invokes the connect function of the mqtt instance; the on_message 
        function of the mqtt instance is overwritten to define handling received 
        messages by a method in this class.
    disconnect_mqtt()
        Releases the mqtt connection to the broker.
    connect_ads(ams_netID, host, create_route=False)
        Invokes the connect function of the ads instance.
    disconnect_ads()
        Releases the ads connection to the plc.
    start_mqtt()
        Invokes the mqtt instance start function. This creates the mqtt threading 
        enabling listening for received messages. Afterwards the public method 
        of this class is called.
    listen(client=None, userdata=None, msg=None, sub_format='simple_json')
        Overrides the on_message function for received mnessages from the broker 
        and handles parsing and transferring the relevant data to the ads end point
    publish(pub_format='simple_json')
        Loops through a list of observations to be published and handles parsing 
        and transferring the relevant data to the mqtt end point