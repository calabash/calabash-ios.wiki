**The topics on this page change regularly.**

**Beware of linking directly to topic headers.**

### Azure DevOps Test (formally Test Cloud)

The Calabash iOS and Android gems have removed their `json` and `cucumber` version restrictions.  This allows users to upgrade their ruby stacks.  Azure DevOps Test (formally Test Cloud) users need to continue to use the older json and cucumber versions.

Add these entries to your Gemfile:

```
gem "json", "1.8.6"
gem "cucumber", "2.99.0"
```