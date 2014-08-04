You can make your own custom schemes by subclassing Scheme and implementing a few methods for the TableScheme object to hook into. 

### Initialization

All schemes are initialized using the ```init()``` method. Subclasses are required to implement this, even if it doesn't do anything. This is to support a Swift language feature of template initialization. 

When you subclass Scheme, you should also mark your override of ```init()``` as ```required```.

### Validity

When schemes are being created they have the ```isValid() -> Bool``` method called on them before being added to a SchemeSet. This is an important step to ensure that required parameters are defined on the Scheme since all parameters are optional (since the schemes are always initialized with ```init()```). You should override this method and check that all of your required properties are set. 

Typically you'll need to ensure your scheme has a way to have its cells configured, and that it has a reuse identifier to get dequeued.

### Reuse Identifier

Each scheme must provide a Reuse Identifier based on its relative index. You do provide this by overriding ```public func reuseIdentifierForRelativeIndex(relativeIndex: Int) -> String?```. A TableScheme object will invoke this method during the ```UITableViewDataSource.tableView(tableView: UITableView!, cellForRowAtIndexPath: NSIndexPath!) -> UITableViewCell!``` method to determine the reuse identifier to send to ```UITableView.dequeueReusableCellWithIdentifier(identifier: String!, forIndexPath indexPath: NSIndexPath!) -> AnyObject!```.

If your custom scheme doesn't support multiple cells you can ignore the relativeIndex parameter and simply return the correct reuseIdentifier.

### Configuring Cell

The TableScheme class will call ```public func configureCell(cell: UITableViewCell, withRelativeIndex relativeIndex: Int``` after obtaining a cell from the tableView dequeue method. You should override this method to call any configuration code your scheme supports. A common pattern with the built-in schemes is to let the user set a configurationHandler on the scheme when constructing the scheme, and it is called in this method. Some built-ins have multiple kinds of configuration handlers based on the state of the scheme.

### Cell Selection

The TableScheme class will call ```public func selectCell(cell: UITableViewCell, inTableView tableView: UITableView, inSection section: Int, havingRowsBeforeScheme rowsBeforeScheme: Int, withRelativeIndex relativeIndex: Int)``` when the ```handleSelectionInTableView(tableView: UITableView, forIndexPath indexPath: NSIndexPath)``` method is called on it. This method is typically called by the UITableViewDelegate when it receives the ```UITableViewDelegate.tableView(tableView: UITableView, didSelectIndexPath indexPath: NSIndexPath)```. 

You should add a selection handler to your custom scheme that is called when this method is called, similar to how the built-in schemes do. You're free to modify the UITableView to change how many cells your scheme is presenting, but you shouldn't add or remove ones being displayed to other schemes.

### Height

The TableScheme class will call ```public func heightForRelativeIndex(relativeIndex: Int) -> RowHeight``` when the ```heightInTableView(tableView: UITableView, forIndexPath indexPath: NSIndexPath) -> CGFloat``` method is called on it. This method is typically called by the UITableViewDelegate when it receives the ```UITableViewDelegate.tableView(tableView: UITableView, heightForRowAtIndexPath indexPath: NSIndexPath)```.

You should add either a specific height, an array of heights, or a closure to determine the height on your scheme, similar to how the built-in schemes do.

### Equality

You should also overload ```public func ==(lys: YourScheme, rhs: YourScheme) -> Bool``` to allow searching for schemes in a collection, but it isn't required.

### Questions

If you have any questions about creating custom schemes you can [contact us](../#contact). You can also refer to the built-in schemes as a reference. Happy coding!