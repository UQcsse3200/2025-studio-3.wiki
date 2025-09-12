# Dialogs

A dialog system has been developed so that you can display messages to the user with ease.

![Dialog](https://github.com/user-attachments/assets/aa710b71-a671-4cfd-a44e-8f30d4c53d27)

## Features

- **Three Dialog Types**: INFO, WARNING, and ERROR with appropriate styling
- **Callback System**: Handle user interactions (confirm, cancel, close)
- **Animations**: Smooth fade in/out transitions
- **Auto-dismiss**: Optional automatic dismissal after a specified delay
- **Easy Integration**: Simple API for quick dialog creation

## Quick Start

### Service Registration

First, register the DialogService in your screen initialization:

```java
ServiceLocator.registerDialogService(new DialogService());
```

Second, ensure the dialog asset is loaded in the screen:

```java
private static final String[] screenTextures = {
  "images/dialog.png"
};
```

### Triggering a Dialog

```java
// Get the service instance
DialogService dialogService = ServiceLocator.getDialogService();
dialogService.info("Information", "This is an info message");
```

## Dialog Types

* INFO: Neutral information, notifications

* WARNING: Potential issues, confirmations

* ERROR: Error messages, critical issues

## API Reference

- `info(String title, String message, onClose?)` - Show info dialog
- `warning(String title, String message, onConfirm?, onCancel?)` - Show warning dialog
- `error(String title, String message, onClose?)` - Show error dialog
- `hideAllDialogs()` - Hide all active dialogs
- `getActiveDialogCount()` - Get number of active dialogs
- `hasActiveDialogs()` - Check if any dialogs are active
- `getActiveDialogs()` - Get list of active dialog components

## Testing Plan