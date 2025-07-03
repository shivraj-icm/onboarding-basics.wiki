# MongoDB Regex Patterns Guide

A detailed guide to using **regular expressions (regex)** in **MongoDB** with the `$regex` operator. MongoDB supports **JavaScript-style regex**.

---

## ✅ Regex Basics (Cheat Sheet)

| Pattern   | Description                                 | Example                                |
|-----------|---------------------------------------------|----------------------------------------|
| `.`       | Any single character except newline          | `b.t` matches `bat`, `bit`, etc.       |
| `^`       | Start of string                              | `^A` matches strings starting with A   |
| `$`       | End of string                                | `z$` matches strings ending with z     |
| `*`       | 0 or more of the previous element            | `lo*` matches `l`, `lo`, `loo`, etc.   |
| `+`       | 1 or more of the previous element            | `lo+` matches `lo`, `loo`, not `l`     |
| `?`       | 0 or 1 of the previous element               | `lo?` matches `l`, `lo`                |
| `|`       | Alternation (OR)                             | `cat|dog` matches `cat` or `dog`       |
| `[]`      | Match any character inside brackets          | `[aeiou]` matches any vowel            |
| `[^]`     | Match any character NOT inside brackets      | `[^aeiou]` matches consonants          |
| `( )`     | Grouping                                     | `(ab)+` matches `ab`, `abab`, etc.     |
| `{n}`     | Exactly n repetitions                        | `a{3}` matches `aaa`                   |
| `{n,}`    | n or more repetitions                        | `a{2,}` matches `aa`, `aaa`, etc.      |
| `{n,m}`   | Between n and m repetitions                  | `a{2,4}` matches `aa`, `aaa`, `aaaa`   |

---

## 🔍 MongoDB Usage Syntax

```js
db.collection.find({ field: { $regex: /pattern/, $options: "i" } })
// or
db.collection.find({ field: { $regex: "pattern", $options: "i" } })
```

---

## 📘 Useful Patterns in Practice

| Pattern       | Purpose                                        | MongoDB Example                            |
|---------------|------------------------------------------------|--------------------------------------------|
| `^A`          | Starts with "A"                                | `{ name: { $regex: "^A" } }`               |
| `z$`          | Ends with "z"                                  | `{ name: { $regex: "z$" } }`               |
| `^A.*z$`      | Starts with A, ends with z                     | `{ name: { $regex: "^A.*z$" } }`           |
| `\d`         | Any digit (0–9)                                | `{ phone: { $regex: "\\d" } }`           |
| `\D`         | Any non-digit                                  | `{ text: { $regex: "\\D" } }`            |
| `\w`         | Any word character (letter, digit, underscore) | `{ username: { $regex: "\\w+" } }`       |
| `\W`         | Any non-word character                         | `{ text: { $regex: "\\W+" } }`           |
| `[A-Za-z0-9]` | Any alphanumeric character                     | `{ code: { $regex: "[A-Za-z0-9]" } }`      |
| `(?i)`        | Inline case-insensitive mode                   | `{ name: { $regex: "(?i)^admin" } }`       |

---

## 🧪 Regex Options

| Option | Description                                          |
|--------|------------------------------------------------------|
| `i`    | Case-insensitive matching                            |
| `m`    | Multiline mode (affects `^` and `$`)                 |
| `s`    | Dot (`.`) matches newline as well                    |
| `x`    | Ignore whitespace and allow comments in pattern      |

---

## 🛠️ MongoDB Regex Examples

### 🔹 Match emails ending with "gmail.com"
```js
db.users.find({ email: { $regex: "@gmail\\.com$", $options: "i" } })
```

### 🔹 Match names containing only digits
```js
db.users.find({ name: { $regex: "^[0-9]+$" } })
```

### 🔹 Match names that do NOT contain any digits
```js
db.users.find({ name: { $regex: "^[^0-9]+$" } })
```

### 🔹 Match usernames like "user123", "admin22", etc.
```js
db.users.find({ username: { $regex: "^[a-z]+\\d+$", $options: "i" } })
```

---

## ❗ Escaping Special Characters

When using special characters like `.`, `*`, `+`, `?`, etc., you need to escape them with double backslashes (`\\`):

Example:
```js
db.logs.find({ message: { $regex: "Error\\." } }) // Matches "Error."
```

---

