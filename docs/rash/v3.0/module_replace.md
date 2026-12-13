---
title: replace
weight: 5154
indent: true
---

{% raw %}
# replace

Replace all instances of a particular string in a file using a back-referenced regular expression.

## Attributes

```yaml
check_mode:
  support: full
```

## Parameters

| Parameter | Required | Type    | Values | Description                                                                                                                                                                                                                                                                                 |
|-----------|----------|---------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| path      | true     | string  |        | The file to modify.                                                                                                                                                                                                                                                                         |
| regexp    | true     | string  |        | The regular expression to look for in the contents of the file. Uses [Rust regular expressions](https://docs.rs/regex/latest/regex/#syntax). Use `(?m)` to make `^` and `$` match the beginning and end of each line. |
| replace   |          | string  |        | The string to replace regexp matches. Capture groups can be referenced with `$1`, `${1}` or `${name}`. Use `$$` for a literal dollar sign. If not set, matches are removed entirely. **[default: `""`]**                                                                                 |
| backup    |          | boolean |        | Create a backup file including the timestamp information so you can get the original file back if you somehow clobbered it incorrectly. **[default: `false`]**                                                                                                                              |
| validate  |          | string  |        | The validation command to run before copying the updated file into the final destination. A temporary file path is used to validate, passed in through %s which must be present.                                                                                                            |
| after     |          | string  |        | If specified, only content after this match will be replaced/removed. Can be used in combination with before. Uses [Rust regular expressions](https://docs.rs/regex/latest/regex/#syntax). Uses DOTALL, which means the . special character can match newlines.                           |
| before    |          | string  |        | If specified, only content before this match will be replaced/removed. Can be used in combination with after. Uses [Rust regular expressions](https://docs.rs/regex/latest/regex/#syntax). Uses DOTALL, which means the . special character can match newlines.                           |
| encoding  |          | string  |        | The character encoding for reading and writing the file. **[default: `"utf-8"`]**                                                                                                                                                                                                           |

## Examples

```yaml
- replace:
    path: /etc/hosts
    regexp: '(?m)([ \t]+)old\.host\.name([ \t]+.*)?$'
    replace: '${1}new.host.name${2}'

- replace:
    path: /etc/apache2/sites-available/default.conf
    after: 'NameVirtualHost [*]'
    regexp: '(?m)^(.+)$'
    replace: '# ${1}'

- replace:
    path: /etc/ssh/sshd_config
    regexp: '(?m)^(ListenAddress[ ]+)[^\n]+$'
    replace: '${1}0.0.0.0'
    backup: true

- replace:
    path: /etc/apache/ports
    regexp: '(?m)^(NameVirtualHost|Listen)[ \t]+80[ \t]*$'
    replace: '${1} 127.0.0.1:8080'
    validate: '/usr/sbin/apache2ctl -f %s -t'
```

{% endraw %}