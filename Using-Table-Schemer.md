The primary class in TableSchemer is the TableScheme class. This class implements the UITableViewDataSource protocol. It contains an array of SchemeSet objects, which map to a table view section. Each SchemeSet has an array of Scheme objects. Each Scheme object represents one or more cells in your table.

## Creating a TableScheme

The recommended approach to creating a TableScheme is using the closure syntax provided by the init(buildHandler) convenience initializer. This allows you to group the table scheme creation in one block, and visually see how the layout of the table will look. Here's an example of creating a single BasicScheme cell:

```swift
let tableScheme = TableScheme() { (builder) in
    builder.buildSchemeSet { (builder) in
        builder.name = "Section Header"
                
        builder.buildScheme { (scheme: BasicScheme) in
            scheme.reuseIdentifier = "CellIdentifier"
                    
            scheme.configurationHandler = { (cell) in
                cell.textLabel.text = "My Cell"
            }
        }
    }
}
```

Note that the ReuseIdentifier used must be registered with the UITableView instance that the tableScheme is the data source for, or the cell won't be able to be created.

Each Scheme object has an isValid property. This property determines if the Scheme has all the required properties configured on it. This property is checked by the builder object before instantiating the SchemeSet. If it doesn't have the correct properties, an assertion will be thrown. This allows you to be sure your scheme is configured correctly at development time. If the TableScheme is created in Release builds, and it doesn't pass validation, it won't be added to the SchemeSet.

## Schemes are Generic

All built-in Scheme objects require at least one generic type to represent the UITableViewCell that it vends. Some Schemes can have multiple cell types, but due to how typing works in Swift, you'll have to do a conditional cast to get the proper cell type when configuring.

If your Scheme is just a regular UITableViewCell, you don't need to provide the generic, as shown above. If it does, you'll just pass the type like so:

```swift
builder.buildScheme { (scheme: BasicScheme<InputFieldCell>) in 
}
```

When creating a custom Scheme, you aren't forced to use Generics like the built-in Schemes, but it is recommended. More details on that in Creating Custom Schemes.

## Handling Selection

TableScheme allows you to set selection handlers on your Scheme classes. Because TableScheme conforms to UITableViewDataSource, and height is part of UITableViewDelegate, you'll have to forward selection from your delegate to the TableScheme class. This was designed this way so you can keep your view controller the delegate, as is typical, and use the TableScheme for the datasource.

Selections are handled by the TableScheme like so:

```swift
func tableView(tableView: UITableView!, didSelectRowAtIndexPath indexPath: NSIndexPath!) {
    tableScheme.handleSelectionInTableView(tableView, forIndexPath: indexPath)
}
```

## Handling Height

If you aren't handling height through Auto Layout you can have height handled by your scheme objects. Each Scheme object handles height in its own way. See the Built-in Schemes section for more details on that. 

Because TableScheme conforms to UITableViewDataSource, and selection is part of UITableViewDelegate, you'll have to forward height calculations from your delegate to the TableScheme class. This was designed this way so you can keep your view controller the delegate, as is typical, and use the TableScheme for the datasource.

```swift
tableView(tableView: UITableView!, heightForRowAtIndexPath indexPath: NSIndexPath!) -> CGFloat {
    return tableScheme.heightInTableView(tableView, forIndexPath: indexPath)
}
```

## Built-in Schemes

These are the Scheme classes that are currently provided by TableSchemer. Note that in each section, handling height and selection are dependent on the delegate forwarding these tasks to the TableScheme instance.

### BasicScheme

This is your most basic scheme type. It represents a single cell, and is probably the most common Scheme you'll use.

A BasicScheme requires a reuseIdentifier and a configurationHandler. The reuseIdentifier is used to dequeue a cell, and the configurationHandler is called when the cell is configured.

A BasicScheme also supports height, which defaults to using the table height, and a selection handler for when the user selects a cell.

Example:

```swift
builder.buildScheme { (scheme: BasicScheme) in
    scheme.reuseIdentifier = "ReuseIdentifier"
    scheme.height = 80.0
    scheme.configurationHandler = { (cell) in
        cell.textLabel.text = "Tap here to see the next controller"
        cell.accessoryType = .DisclosureIndicator
    }
                    
    scheme.selectionHandler = { [unowned(unsafe) self] (cell, scheme) in
        let controller = SomeViewController()
        self.navigationController.pushViewController(controller, animated: true)
    }
}
```