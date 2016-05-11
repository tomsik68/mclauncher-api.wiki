### What is a rule list?

This.
```
  "rules": [
    {
      "action": "allow"
    },
    {
      "action": "disallow",
      "os": {
        "name": "osx",
        "version": "^10\\.5\\.\\d$"
      }
    }
  ],
  "incompatibilityReason": "There is a bug in LWJGL which makes it incompatible with OSX 10.5.8. Please go to New Profile and use 1.5.2 for now. Sorry!"

```

It's essentially list of rules that describe compatibility of given component(might be version or library...) with various operating systems and their versions.

### Satisfying rule list

**In other pages, I'm using the term rule list is "satisfied". I'm now going to clarify what that means**

---

Before I talk about the list as whole thing, let's talk about rules at first. Rule is either system-specific or general. General rules don't have operating system nor version specified. System-specific rules have either operating system name or both os name and version specified. General rules apply to every operating system.

System-specific rules have an "os" section. This section contains 1 or 2 keys.
The first one is name of operating system - it's an enumerated type and valid values are: `windows`, `linux`, `osx`.
The second one is a version. The version is actually a java regular expression, which is then matched against `System.getProperty("os.version")`.

The section works like this: If there's a version, there must be name. If there's only name, the rule applies to all versions of that os. If there's both name and version, both name and version need to match for the rule to apply.

There are a two simple rules to evaluate(or find out whether the list is satisfied) the list.

1. Empty list is not satisfied.
2. Non-empty list always behaves based on last action that applies to host operating system.

The most common rule list is, that the first rule is a general rule that allows compatibility on all systems. The second rule disallows some lwjgl versions on some osx versions. On other systems, action is set to allow and second rule is ignored. On mac os, action is allow and then the second rule sets action to disallow on targetted osx systems.