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