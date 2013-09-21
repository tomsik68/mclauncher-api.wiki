= Intro =
This page will cover saving/loading the login information as specified by yggdrassil login system. The key difference is that it elliminates vulnerability of your password. Your password is no longer saved. Instead of password, client saves your so-called session ID. Session ID can be spoofed, but it changes every time you login and you can still login with your password instead.
= Format =
The login information is saved in JSON format in file .minecraft/launcher_profiles.json.