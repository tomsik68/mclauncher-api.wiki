### Summary
This API Guide will conclude how to login using mclauncher-api.
To start with any login, you need to get a profile. Either load it or get it from GUI text fields, it's up to you. On this page, I assume you've loaded a profile to `profile` variable.
### Deciding on which login system you should use
Minecraft contains 2 login systems. First one is the legacy login and the other one is called yggdrassil.
Yggdrassil is newer, so I recommend you use it.

### Logging in legacy style
So legacy login with the API is extremely simple. All you need to do is this:

`LegacyLoginService loginService = new LegacyLoginService();`

`ISession session = loginService.login(profile);`