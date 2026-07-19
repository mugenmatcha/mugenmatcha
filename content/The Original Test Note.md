---
keywords:
aliases:
tags:
created: 2026-07-17
description:
title:
permalink: primordial-note
cover:
modified:
draft: false
comments: true
enableToc: true
---
Hello, this is a test note. 

I will be applying css changes to this note and see how it displays on the browser and on the page. 

I will also be trying out different plugins within this note. Albeit, it won't be visible to anyone other than those reading the github repository. Why are you reading the github repository?

I shall try to entertain your curious brain.

---

Hello me, in the future, you are probably looking for 
```
npx quartz build --serve
```

You may now visit 
```
http://localhost:8080
```
---

Lovelots,
Mugenmatcha
Wielder of the primordial power of infinitea


---
## Test 0.01
Hello world. Why are you not hiding properties?

This has been resolved. The option to hide the properties could only be set at the quartz.config.yaml file. Silly me. 

```yaml
  - source: github:quartz-community/note-properties
    enabled: true
    options:
      includeAll: false
      includedProperties:
        - description
        - tags
        - aliases
      excludedProperties: []
      hidePropertiesView: true
      delimiters: ---
      language: yaml
```

Here, the `hidePropertiesView` has been set to `true`


## Test 0.02