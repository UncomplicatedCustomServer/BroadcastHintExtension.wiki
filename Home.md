# BroadcastHint Extension for [UCR](https://https://github.com/FoxWorn3365/UncomplicatedCustomRoles)
This extension adds support for broadcasts, hints and CASSIE messages within some events to expand the base function of UncomplicatedCustomRoles.

## Configuration
The configuration is entirly in the main config file of EXILED and has only one entry: `events`.\
In C# should look like that:
```csharp
public Dictionary<int, Dictionary<CustomRoleEvent, BroadcastHint>> Events
```
We have two dictionaries, one inside the other.\n
In YAML should look something like that
```yaml
events:
  1:
    OnDied:
      broadcast_content: My beautiful broadcast
      broadcast_duration: 2
      broadcast_visibility: All
      HintContent: "The biggest hint <size=100>EVER</size>"
      HintDuration: 2
      CassieMessage: 
      CassieSubtitles:
```
In the `event` dictionary the key must be an int and it will be the CustomRole ID for these events.

### Available events
```csharp
internal enum CustomRoleEvent
{
    OnSpawned,
    OnDied,
    OnDamaged,
    OnDamaging,
    OnInteractingDoor,
    OnInteractingElevator
}
```