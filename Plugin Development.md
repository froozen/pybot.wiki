Plugin Development
==================

## Creating a basic command
```python
from pybot import plugin_manager, irc

def hello_command ( command, server ):
    # Create the event to be sent
    hello_event = irc.Irc_event ( "PRIVMSG", command.event.args [ 0 ], "Hello." )
    # Send the event
    server.send_event ( hello_event )

## Register the command
plugin_manager.register_command ( "hello", hello_command )
```

This code creates a command that can be called by writing `)hello` in the channel.

## Creating a basic handler
```python
from pybot import plugin_manager, irc

def on_join ( event, server ):
    # Create the event
    hello_event = irc.Irc_event ( "PRIVMSG", command.event.args [ 0 ], "Hello." )
    # Send the event
    server.send_event ( hello_event )

# Register the event handler
plugin_manager.register_event_handler ( "JON", on_join )
```

This code creates a handler that writes `Hello.` in the channel every time someone joins.
