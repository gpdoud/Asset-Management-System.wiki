# Service Record Model
### Record for service or maintenance of an asset

    Id: number;         // primary key, identity
    AssetId: number;    // foreign key to Asset.Id
    DocumentId: number; // scan of the invoice
    Date: Date;         // date service was done
    Total: number;      // invoice total
    Notes: string;      // any notes