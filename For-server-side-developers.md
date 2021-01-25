chat-icon-api registers a plugin channel called `chat-icon-api:chat/with_icon` that can be used by server-side mods or plugins to send messages with icons, but do note that these REQUIRE that the texture be present on the client, either via a resource pack or a mod.
The channel is server->client only and this messages look like this:

Name | Type (for mod developers) | Description
---|---|---
icon | Identifier | The path to the texture on the client in the form `namespace:path`
message | JSON Text | The actual chat message to send, following Minecraft's JSON Text encoding.