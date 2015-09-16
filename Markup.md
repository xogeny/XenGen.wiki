# Variable Markup

This document specifies the details of how variables are documented.

The general syntax for markup is to add a special substring (delimited with `{` and `}`) to variable descriptions.  Such descriptions will have the general form:

```
"Description @{[GroupName|][Style:][LabelString]}"
```

In this form, the `[]`s indicate options contents.  So, for example, the following is a legal example:

```
"Some variable with no group, style or label {}"
```

Of course, from this formal description we can see that all of the following are legal examples:

   * `"ABC @{XYZ|}"`
   * `"ABC @{StyleSpec:}"`
   * `"ABC @{A Label}"`

The formal regular expression for this would be:

```
([^\\{]+)?(@\\{(([^\\|]*)\\|)?(([^:]*):)?([^\\}]*)?\\})?
```

## Parameters

For parameters, the `GroupName` is used to indicate the category that a given parameter belongs to.  If no value is given for `GroupName` (or an empty string is specified), it is assumed that the parameter doesn't belong to any particular group.

> Question: Should a `/` in a group name be interpreted as a hierarchical separated to allow the specification of
> sub-groups?  Furthermore, should the number of `/` be limited to one or should more be allowed?

The `Style` is used to indicate how a given form element should be rendered.  If no value is given for `Style` (or an empty string is specified), then a default style will be assigned.  Currently supported options for `Style` on a parameter include:

    * `slider`: parameter is rendered as a slider (assumes the parameter has both a `min` and `max` limit specified)
    * `switch`: parameter is treated as having two possible values, `1` and `0`.

The `LabelString` is used as the label for the variable.  If no value is given for `LabelString` (or an empty string is specified), then the name of the variable will be used as a label.

## Outputs

For outputs, the `GroupName` and `LabelString` are used just as they are for parameters.  The `Style` parameter is used to specify the way that the output should be rendered.  Currently supported options for `Style` on an output include:

  * `plot`: Render in a plot
  * `gauge`: Render as a gauge (assumes the output has both a `min` and `max` limit specified)

