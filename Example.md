An example of a full AP ready for parsing.

```
{       
        "start": {
                "type": "loading",
                "transitions": [["onDone", "s0"]]
        },
        "s0": {
                "type": "read",
                "question": "Carefully read the comment and its context below.",
                "transitions": [["NEXT", "s1"]]

        },
        "s1": {
                "type": "boolean",
                "question": "Is this a hateful comment?",
                "column": "hateful",
                "saveAll": true,
                "transitions": [["YES", "s2"],
                                ["NO", "end"]]
        },
        "s2": {
                "type": "select",
                "question": "Who is the target?",
                "options": ["refugee", "politician", "other"],
                "nextState": "s3",
                "transitions": [["migrant"], ["save"],
                                ["politician", ["save"]],
                                ["other"]]
        },
        "s3": {
                "type": "checkmark",
                "question": "What are the topics of the comment?",
                "options": ["health", "economy", "environment", "other"],
                "transitions": [["NEXT", "s4", ["save"]]]
        },
        "s4": {
                "type": "label",
                "question": "Label all topics.",
                "transitions": [["NEXT", "end", ["save"]]]
                }
}

```

We can save this content in a file called `protocol.json` and then proceed to setup the server by running `setup.sh` as described in [`README.md`](https://github.com/uds-lsv/human/blob/master/README.md).