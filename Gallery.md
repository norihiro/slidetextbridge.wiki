### Adjusting line breaks in Japanese

4-line text becomes 2 lines.

![Screenshot 2025-06-26 20-10-37](https://github.com/user-attachments/assets/b4193e4c-4e3b-4b3f-8884-e375bfc5f139)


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
