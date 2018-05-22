# Variable Markup

This document specifies the details of how variables are documented.

The general syntax for markup is to add a special substring to variable descriptions.  The substring starts with `@{` and ends with `}`.  The presences of the `@` avoids confusion with descriptions that might include literal arrays (*e.g.,* `{x, y}`).  Such descriptions will have the general form:

```
"Description @{[GroupName|][Style:][LabelString]}"
```

In this form, the `[]`s indicate optional contents.  So, for example, the following is a legal example:

```
"Some variable with no group, style or label @{}"
```

Of course, from this formal description we can see that all of the following are legal examples:

   * `"ABC @{XYZ|}"`
   * `"ABC @{StyleSpec:}"`
   * `"ABC @{A Label}"`

The formal regular expression for this would be:

```
([^@]+)?(@\\{(([^\\|]*)\\|)?(([^:]*):)?([^\\}]*)?\\})?
```

## Parameters

For parameters, the `GroupName` is used to indicate the category that a given parameter belongs to.  If no value is given for `GroupName` (or an empty string is specified), it is assumed that the parameter doesn't belong to any particular group.

The `Style` is used to indicate how a given form element should be rendered.  If no value is given for `Style` (or an empty string is specified), then a default style will be assigned.  Currently supported options for `Style` on a parameter include:

    * `slider`: parameter is rendered as a slider (assumes the parameter has both a `min` and `max` limit specified)
    * `switch`: parameter is treated as having two possible values, `1` and `0`.

The `LabelString` is used as the label for the variable.  If no value is given for `LabelString` (or an empty string is specified), then the name of the variable will be used as a label.

## Outputs

For outputs, the `GroupName` and `LabelString` are used just as they are for parameters.  The `Style` parameter is used to specify the way that the output should be rendered.  Currently supported options for `Style` on an output include:

  * `plot`: Render in a plot
  * `gauge`: Render as a gauge (assumes the output has both a `min` and `max` limit specified)

## Predefined Groups

Different tools will interpret the content of these details different.  In `XenGen`, the following special groups are defined:

  * `.sweep1`: Used to identify the first independent variable in a "sweep" study.  The variable must be a **parameter** and there can only be one parameter in this group.
  * `.sweep2`: Used to identify the second independent variable in a "sweep" study.  The variable must be a **parameter** and there can only be one parameter in this group.
  * `conditions`: Any variable not found in one of these special groups is assumed to be part of the "design" of the subsystem.  This group is used to identify **parameters** that are associated with the "environmental/simulation conditions" of the simulation.  For example, if a simulation takes place in a room, that room's air temperature should be placed in the `conditions` group to distinguish it from the engineering design parameters.
  * `report`: This group is used to identify those "summary" **output** variables that are of interest in a "sweep" study.  Each variable in the `report` group will be included in tabulated and plotted summaries of the sweep.

Any **parameters** not part of one of these special groups are, as previously discussed, considered part of the engineering design of the underlying system.  Any **outputs** not part of the `report` group are considered to be signals of interest and may be shown in plots of transient results, for example.

# Examples

Here are some examples of how to declare Modelica variables and what their special annotations mean in a XenGen context:

## Experimental/Environmental/Simulation Conditions

```
parameter Modelica.SIunits.Temperature T_in "Inlet temperature measured at the entrance @{conditions|Inlet Temperature}";
```

This variable will be assumed to be an environmental condition because it is a member of the `conditions` group.  Furthermore, it will be labeled as `Inlet Temperature` and if a longer description is required, the string `"Inlet temperature measured at the entrance"` will be used.

## Design Variables

```
parameter Modelica.SIunits.Diameter bd "Cylinder Bore @{Cylinder|Bore Diameter}"
parameter Modelica.SIunits.Length str(min=0.04,max=0.12) "@{Cylinder|slider:Stroke}"
parameter Modelica.SIunits.Density hd "@{Materials|Head Density}"
```

Here we have two groups, `Cylinder` and `Materials`.  The parameters `bd` and `str` will appear in the `Cylinder` group under the names *Bore Diameter* and *Stroke*, respectively.  The *Stroke* will have a "slider" style.  The `Materials` group will contain only one parameter, `hd`.  The name for the `hd` parameter will be *Head Density*.

Because none of these group names are "special", they will all be interpreted as design parameters.

## Sweep Variables

```
parameter Modelica.SIunits.MassFlowRate amdot "@{.sweep1|Air Flow Rate}";
parameter Modelica.SIunits.MassFlowRate cmdot "@{.sweep2|Coolant Flow Rate}";
```

These declarations show that the model developer wants the application to perform a 2D design of experiments using the variable `amdot` as the first independent variable in the DOE and `cmdot` as the second independent variable.

## Output Variables

```
output Modelica.SIunits.Temperature Tair_out "@{Temperatures|Air Outlet Temperature}";
output Modelica.SIunits.Temperature Tcool_out "@{Temperatures|Coolant Outlet Temperature}";
output Modelica.SIunits.Pressure pair_out "@{Pressures|Air Outlet Pressure}";
```

This specifies two output signal groups, `Temperatures` and `Pressures`.  The `Temperatures` group contains two signals, `Tair_out` and `Tcool_out`, while the `Pressures` group contains only one variable, `pair_out`.  If referenced in a plot, for example, these signals will have the labels *Air Outlet Temperature*, *Coolant Outlet Temperature* and *Air Outlet Pressure*, respectively.
