## Table of Contents

1. [Java Formatter](#user-interface)

# Java Formatter

This is the default formatter for development with java. This can be imported into either VsCode or Eclipse to format the code to a common standard. It can be downloaded [here](https://github.com/hydroponics-system/documentation/blob/master/java/formatter.xml) from this repo.

## VsCode

In vscode you have to set the import threshold for static imports. It will also help to set format on save in the settings.json.

```json
  "[java]": {
    "editor.codeActionsOnSave": {
      "source.fixAll.tslint": true,
      "source.organizeImports": true
    },
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "redhat.java"
  },
  "java.format.settings.url": ".../java-formatter.xml",
  "java.sources.organizeImports.staticStarThreshold": 1
```
