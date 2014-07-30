You can make your own custom schemes by subclassing Scheme and implementing a few methods for the TableScheme object to hook into. 

### Initialization

All schemes are initialized using a the ```init()``` method. Subclasses are required to implement this, even if it doesn't do anything. This is to support a Swift language feature of template initialization. 

When you subclass Scheme, you should also mark your override of ```init()``` as ```required```.

### Reuse Identifier

Each scheme must provide a Reuse Identifier based on its relative index. You do provide this by overriding ```public func reuseIdentifierForRelativeIndex(relativeIndex: Int) -> String?```. A TableScheme object will invoke this method during the ```UITableViewDataSource.tableView(tableView: UITableView!, cellForRowAtIndexPath: NSIndexPath!) -> UITableViewCell!``` method to determine the reuse identifier to send to ```UITableView.dequeueReusableCellWithIdentifier(identifier: String!, forIndexPath indexPath: NSIndexPath!) -> AnyObject!```.

If your custom scheme doesn't support multiple cells you can ignore the relativeIndex parameter and simply return the correct reuseIdentifier. 