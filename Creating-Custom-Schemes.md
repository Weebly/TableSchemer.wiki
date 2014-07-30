You can make your own custom schemes by subclassing Scheme and implementing a few methods for the TableScheme object to hook into. 

## Reuse Identifier

Each scheme must provide a Reuse Identifier based on its relative index. You do provide this by overriding ```swift public fund reuseIdentifierForRelativeIndex(relativeIndex: Int) -> String?```. A TableScheme object will invoke this method during the ```swift UITableViewDataSource.tableView(tableView: UITableView!, cellForRowAtIndexPath: NSIndexPath!) -> UITableViewCell!``` method to determine the reuse identifier to send to ```swift UITableView.dequeueReusableCellWithIdentifier(identifier: String!, forIndexPath indexPath: NSIndexPath!) -> AnyObject!```.

If your custom scheme doesn't support multiple cells you can ignore the relativeIndex parameter and simply return the correct reuseIdentifier. 