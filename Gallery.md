### Adjusting line breaks in Japanese

![Ja lyrics example](https://github.com/user-attachments/assets/beee0eb9-dcbf-4f05-8a6c-b7d4a23bc437)
![Ja bible verse example](https://github.com/user-attachments/assets/c1df6d30-9481-40c3-ba8e-9ee51e984d59)



**config.yaml:**
```yaml
steps:
  - type: ppt

  # Select 38pt and bigger texts so that the title is excluded.
  - type: jmespath
    filter: shapes[?text_frame.text_range.font.size>=`38`]

  - type: linebreak
    split_long_line: 38
    split_nowrap: "、。」』,."
    joined_column_max: 32

  - type: stdout
    json: false
    name: the_last

  - type: obsws
    url: ws://localhost:4455/
    password:
    source_name: 'Text'
```
