### Why is my map blank? I only see a blue background.
> The map can only show regions that have been rendered. Regions only get rendered when they are saved. Do a `/livemap fullrender` to render _all_ the world's regions that have been generated.
> 
> If you still don't see any tiles generating, then you likely forgot to generate a [`colormap`](Colormap-Json). Do this first before running the fullrender.

### I only see a small part of the world / There are holes or missing chunks in the map
> The map cannot render chunks that do not exist. Try the `/wgen pregen` command to generate more chunks, or have your players explore the world more.

### The mod is erroring/crashing on startup. Please Halp!
> This could be for a number of reasons. Check your server log to find out more information. The most common possible issues are:
> * The port you configured is already in use. Just pick another, or free up the port before use.
> * The port you picked is a reserved port (1-1024). You will need elevated permissions to use these ports, which is highly discouraged (for 
security reasons). Instead, use a higher port and setup a reverse proxy to route to a lower one.
> * Your OS has overly sensitive security restrictions (looking at you, Windows) and requires _any_ port usage to have elevated permissions. You will have to run your server with elevated permissions (not recommended), or [reserve the namespace](https://learn.microsoft.com/en-us/dotnet/framework/wcf/feature-details/configuring-http-and-https#configuring-namespace-reservations) to appease the Windows Gods.

### Why not use HTTPS mode?
> It isn't as easy as just flipping a switch. HTTPS mode requires additional setup of an SSL certificate, and it is not a trivial task. For those that know what they are doing, there is always the option for external web server or a reverse proxy where you can setup your own SSL certs and use HTTPS mode.

### What about feature X or issue Y or suggestion Z?
> This mod is still in the very early stages of development, so nothing is certain yet. Just give me some time ^_^