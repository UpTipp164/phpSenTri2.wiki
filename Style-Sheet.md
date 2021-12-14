# Welcome to the phpSenTri2 Style Sheet!
This Style Sheet will include:
* HTML
* CSS
* PHP
* SQL



## Similarities between ALL Languages

### File Naming/Normal Naming Conventions

As of the moment we are not sure what the best naming convention would be for us. Maybe camelCase or PascalCase for functions and basic_library_structure for the actual file names.  We are trying to not mix up conventions and will eventually decide on a proper case.

### Tabs/Spacing

Throughout all of our code we will use **TABS** for their ease of organization (and because spaces need to be micromanaged).  For reference in our coding boxes we will use TWO spaces to constitute a tab press.

### Comments

Comments are incredibly important and will be used commonly throughout the code to describe the process and functions of each part of the code for both ourselves and the readers.  All comments will follow a spacing rule as in, when possible use single line comments for smaller bits of information and keep them on the same line as the code, and use multiple comment lines when either commenting of pieces of code or when an larger explanation is needed.

### Action Comments

Sometimes Team Members will need to communicate with each other to tell where to mess with the code and what to leave, the user should have Action Comments that draw the eye to areas that need change or need to be discussed.

```
// TODO: for teamMember1 to not touch this bit of code let us discuss it
```



## HTML/PHP/CSS Formatting

### General Tags

All code for HTML and PHP will follow a similar format for how they are typed out, when you start a tag you will end it on the same indentation:
```
<html>
  <?php
    //Code or whatever
  ?>
</html>
```

### Line Tags

IF it is possible to keep tags on one line of code while keeping the code sensible and easy to read, it will be necessary.  This includes parameters inside of tags, try to keep it all on the same line.
```
<html>
  <head>...</head>
  <body>...</body>
</html>
```
and
```
<link href="style.css" rel="stylesheet">
```

### Capitalization

Capitalization is incredibly important as it differentiates tags, styles, and bits of code from one another.  In PHP, CSS, and HTML all tags and functions will be in lowercase, only the naming of functions will be in camelCase. 
```
<html>
  <script>
  </script>
</html>
```



## SQL Formatting

### Capitalization

SQL immediately differs from the languages with its capitalization, all descriptors and tags in SQL should be fully Capitalized, while the names of columns and functions can be in camelCase or any other case type.
```
SELECT * FROM studentsTable;
INNER JOIN teacherTable on studentsTable;
```

### Spacing

There are many possible ways to have spacing in SQL, we could keep all "pre semi colons" on one line or we could split queries onto multiple lines and indent them in spaces so that we understand where the new queries end and begin.
```
SELECT firstName AS fn FROM staff AS s1 
  INNER JOIN students AS s2 ON s2.teacherID = s1.staffNum; 
```
or
```
SELECT firstName AS fn
  FROM staff AS s1
  INNER JOIN students AS s2
    ON s2.teacherID = s1.staffNum; 
```
At the moment the second method is preferred.






