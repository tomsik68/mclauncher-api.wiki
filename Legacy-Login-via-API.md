This page describes how to get session id, player id and other fancy things from player name & password.
Here's the code:
`
IProfile profile = new LegacyProfile("USERNAME/E-MAIL HERE", "PASSWORD HERE");
LegacyLoginService lls = new LegacyLoginService();
ISession session = lls.login(profile);
`
Very easy thing. 
**Please note the login process may take longer, so it's up to you to implement some form of multi-threading.**