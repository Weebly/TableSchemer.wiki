You can make your own custom schemes by subclassing Scheme and implementing a few methods for the TableScheme object to hook into. 

### Initialization

All schemes are initialized using the ```init()``` method. Subclasses are required to implement this, even if it doesn't do anything. This is to support a Swift language feature of template initialization. 

When you subclass Scheme, you should also mark your override of ```init()``` as ```required```.

### Reuse Identifier

Each scheme must provide a Reuse Identifier based on its relative index. You do provide this by overriding ```public func reuseIdentifierForRelativeIndex(relativeIndex: Int) -> String?```. A TableScheme object will invoke this method during the ```UITableViewDataSource.tableView(tableView: UITableView!, cellForRowAtIndexPath: NSIndexPath!) -> UITableViewCell!``` method to determine the reuse identifier to send to ```UITableView.dequeueReusableCellWithIdentifier(identifier: String!, forIndexPath indexPath: NSIndexPath!) -> AnyObject!```.

If your custom scheme doesn't support multiple cells you can ignore the relativeIndex parameter and simply return the correct reuseIdentifier.

### Configuring Cell

The TableScheme class will call ```public func configureCell(cell: UITableViewCell, withRelativeIndex relativeIndex: Int``` after obtaining a cell from the tableView dequeue method. You should override this method to call any configuration code your scheme supports. A common pattern with the built-in schemes is to let the user set a configurationHandler on the scheme when constructing the scheme, and it is called in this method. Some built-ins have multiple kinds of configuration handlers based on the state of the scheme.

### Cell Selection

The TableScheme class will call ```public fund selectCell(cell: UITableViewCell, inTableView tableView: UITableView, inSection section: Int, havingRowsBeforeScheme rowsBeforeScheme: Int, withRelativeIndex relativeIndex: Int)``` when it is passed the ```handleSelectionInTableView(tableView: UITableView, forIndexPath indexPath: NSIndexPath)``` method is called on it. This method is typically called by the UITableViewDelegate when it receives the ```UITableViewDelegate.tableView(tableView: UITableView, didSelectIndexPath indexPath: NSIndexPath)```. 

You should add a selection handler to your custom scheme that is called when this method is called, similar