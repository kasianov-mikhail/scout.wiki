To integrate CloudKit with Scout, follow these steps:

### Enable CloudKit

Ensure CloudKit is enabled in your Apple Developer account and configured for your project. Refer to [Enabling CloudKit in Your App](https://developer.apple.com/documentation/cloudkit/enabling_cloudkit_in_your_app).

> Note: It may take some time for the database to become fully operational.

### Upload Your Database Schema

To upload your database schema to CloudKit, follow these steps:

1. Navigate to the [CloudKit Dashboard](https://icloud.developer.apple.com/dashboard/) and sign in with your Apple Developer account.
2. Choose the CloudKit container associated with your project.
3. In the CloudKit Dashboard, go to the "Schema" section and use the "Import Schema" option to upload your exported [schema file](https://github.com/kasianov-mikhail/scout/blob/034fecbcd1946f33f82e28d6dacae93bfdc37216/Schema).
4. Once your schema is defined, deploy it to the production environment by clicking the "Deploy to Production" button. This ensures that your schema changes are applied and available for use in your application.

### Install Scout

To install Scout using Swift Package Manager, add the following dependency to your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/kasianov-mikhail/scout.git", from: "1.0.0")
]
```

Then, include `Scout` as a dependency for your target:

```swift
targets: [
    .target(
        name: "YourTargetName",
        dependencies: ["Scout"]
    )
]
```

### Configure Scout

Update Scout's configuration to include your CloudKit container identifier and any necessary authentication details.

```swift
import Scout
import Logging

let container = CKContainer(identifier: "YOUR_CONTAINER_ID")

func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil
) -> Bool {
    try? Scout.setup(container: container)
    return true
}
```
