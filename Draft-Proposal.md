# Additions to Filesystem supporting Relative Paths

| Document Number: | DXXXX                      |
|:-----------------|:---------------------------|
| Date:            | 2015-05-12                 |
| Revises:         | None                       |
| Project:         | Programming Language C++   |
| Project number:  | TS 18822                   |
| Reply-to:        | ja11sop                    |

## Introduction

This paper proposes the addition of ...

## Motivation and Scope

The [Filesystem TS - N3940](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3940.html) introduces relative paths.

* They are defined in section **4.18 relative path [fs.def.relative-path]** 
* A decomposition method `relative_path()` is described in section **8.4.9 path decomposition [path.decompose]** 
* Two query methods to determine if a path either `has_relative_path()` or `is_relative()` described in **8.4.10 path query [path.query]**

However there is no way to create a relative path as a path relative to another. Methods are provided to create absolute and canonical paths.

In section **15.1 Absolute [fs.op.absolute]**:
 
```cpp
path absolute(const path& p, const path& base=current_path());
```

and in section **15.2 Canonical [fs.op.canonical]**

```cpp
path canonical(const path& p, const path& base = current_path());
path canonical(const path& p, error_code& ec);
path canonical(const path& p, const path& base, error_code& ec);
```

By providing operations to achieve absolute and canonical paths there is no impediment to providing a similar operation `relative()` that attempts to return a new path relative to some base path. 

