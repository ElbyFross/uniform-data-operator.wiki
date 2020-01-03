# Remarks
A normal situation when some base solutions has a table descriptors and an API to handle them's base features. But the product based on those solutions should has the same descriptors driving for the base ones but with extended of the API and redefining a database paths defined on the base layer.

Such kind of redefinition is provided by the **UDO** via a `DBPathOverride` attribute.

* All the markup attributes that change already defined metadata stored into the `UniformDataOperator.Sql.Markup.Modifiers` namespace.
* `DBPathOverrideAttribute` can be defined only for classes and structures.
* You should define a multiply `DBPathOverride` attributes and bind each to a different type of other marup attributes.
* If the `targetAttribute` value is null then overriding will affect each attribute that has not a binded `DBPathOverrideAttribute`.

# Example
In the following example we will declare some base table and then define a derived one that redefine base params.

#### C# 
```
```

