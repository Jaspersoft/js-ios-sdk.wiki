There are three ways to install the Jaspersoft Mobile SDK for iOS in Xcode:
- Recommended – Linking to it as a static library (iOS) or framework (OS X).
- Alternate – Adding the compiled library to your project.
- Not recommended – Adding it as source code to your project.

Installation by static library linking is slightly longer, but it is the recommended way to install the Mobile SDK because of the following benefits:
- It avoids classname collisions (when different classes have the same name).
- It is independent of ARC (automatic reference counting) that was introduced in Xcode 4.2.
- Re-installing or updating the Mobile SDK is simple.

If you don’t want to link the Jaspersoft Mobile SDK you can install it as a compiled library. The benefits of this approach are:
- All your project files are in one place, without the need to add them separately.
- The installation is simpler.
- Re-installing or updating the Mobile SDK is simple.

However, when installed by adding the compiled library, you may have the following issues:
- You will not have direct access to SDK library source code, therefore you cannot modify it or debug in runtime.
- Class name collisions are possible because Objective-C does not have namespaces.
- The SDK was written for an iOS version earlier than 4.2 and does not use ARC (automatic reference counting).
Supported IDE
Xcode
Development Environment
RestKit library (versions 0.10.1 - 0.10.3)
Server Compatibility
JasperReports Server Community and Commercial releases 4.5.1 or later