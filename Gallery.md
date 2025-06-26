### Adjusting line breaks in Japanese

4-line text becomes 2 lines.

![Screenshot 2025-06-26 19-34-39](https://github.com/user-attachments/assets/07769d45-5a8f-4f12-a528-005c63832905)

**config.yaml:**
```yaml
steps:
  - type: ppt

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
