# DB

Convenience Core Data wrapper

## API

Core Data stack
```
DB
    - initWithName:bundle:

    @ psc
    @ mom
    @ moc

    - newBackgroundContext
    - performBackgroundTask:
```

Category to perform easy fetches
```
NSManagedObject (DB)
    + create:               -> NSManagedObject
    + find:moc:             -> NSManagedObject?
    + findOrCreate:moc:     -> NSManagedObject!
    + fetch:moc             -> [NSManagedObject]
```

Fetched results controller for table view
```
FRCTVC : UITableViewController
    @ frc

    - cellIdentifierForIndexPath:
    - configureCell:atIndexPath:
```

Fetched results controller for collection view
```
FRCCVC : UICollectionViewController
    @ frc

    - cellIdentifierForIndexPath:
    - configureCell:atIndexPath:
```

Category to obtain sort descriptors from model
```
NSManagedObjectModel (DB)
```
