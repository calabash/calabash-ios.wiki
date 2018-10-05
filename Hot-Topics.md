**The topics on this page change regularly.**

**Beware of linking directly to topic headers.**

### 1. App Center Test (formally Xamarin Test Cloud)

The Calabash iOS and Android gems have removed their `json` and `cucumber` version restrictions.  This allows users to upgrade their ruby stacks.  App Center Test (formally Xamarin Test Cloud) users need to continue to use the older json and cucumber versions.

Add these entries to your Gemfile:

```
gem "json", "1.8.6"
gem "cucumber", "2.99.0"
```
