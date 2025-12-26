# HTTP Wake Implementation Plan: iOS

## Overview

Add HTTP-based wake functionality as an alternative to standard Wake-on-LAN (WOL) in moonlight-ios. This mirrors the feature already implemented in moonlight-qt.

## Files to Modify

| File | Changes |
|------|---------|
| `Limelight/Limelight.xcdatamodeld/` | Add `wakeMethod` and `httpWakeUrl` attributes to Host entity |
| `Limelight/Database/TemporaryHost.h` | Add `wakeMethod` and `httpWakeUrl` properties |
| `Limelight/Database/TemporaryHost.m` | Implement property accessors |
| `Limelight/Database/DataManager.m` | Update host serialization |
| `Limelight/Network/WakeOnLanManager.h` | Add HTTP wake method declaration |
| `Limelight/Network/WakeOnLanManager.m` | Implement HTTP wake |
| `Limelight/ViewControllers/MainFrameViewController.m` | Add "Configure Wake" menu item and action sheet |
| `Limelight/en.lproj/Localizable.strings` | Add new strings |

## Implementation Steps

### Step 1: Core Data Model Update

**Add new attributes to Host entity** (Limelight.xcdatamodeld):
- `wakeMethod` (Integer 32) - 0=WOL, 1=HTTP
- `httpWakeUrl` (String, optional)

**Create new model version** (Moonlight v1.11.xcdatamodel) with lightweight migration.

### Step 2: TemporaryHost Updates

**Header (TemporaryHost.h):**
```objc
typedef NS_ENUM(NSInteger, WakeMethod) {
    WakeMethodWOL = 0,
    WakeMethodHTTP = 1
};

@property (nonatomic) WakeMethod wakeMethod;
@property (nonatomic, strong) NSString* httpWakeUrl;
```

**Implementation (TemporaryHost.m):**
```objc
- (WakeMethod)wakeMethod {
    return (WakeMethod)[[_host valueForKey:@"wakeMethod"] integerValue];
}

- (void)setWakeMethod:(WakeMethod)wakeMethod {
    [_host setValue:@(wakeMethod) forKey:@"wakeMethod"];
}

- (NSString*)httpWakeUrl {
    return [_host valueForKey:@"httpWakeUrl"];
}

- (void)setHttpWakeUrl:(NSString*)httpWakeUrl {
    [_host setValue:httpWakeUrl forKey:@"httpWakeUrl"];
}
```

### Step 3: HTTP Wake Implementation (WakeOnLanManager.m)

**Add to header:**
```objc
+(void) wakeHost:(TemporaryHost*)host;  // Existing - now routes to appropriate method
+(void) wakeHostViaWol:(TemporaryHost*)host;
+(void) wakeHostViaHttp:(TemporaryHost*)host;
```

**Implementation:**
```objc
+(void) wakeHost:(TemporaryHost*)host {
    if (host.wakeMethod == WakeMethodHTTP) {
        [self wakeHostViaHttp:host];
    } else {
        [self wakeHostViaWol:host];
    }
}

+(void) wakeHostViaHttp:(TemporaryHost*)host {
    if (host.httpWakeUrl == nil || host.httpWakeUrl.length == 0) {
        Log(LOG_W, @"No HTTP wake URL configured for %@", host.name);
        return;
    }

    // Expand URL template
    NSString* url = host.httpWakeUrl;
    url = [url stringByReplacingOccurrencesOfString:@"{mac}"
                                         withString:host.mac ?: @""];
    url = [url stringByReplacingOccurrencesOfString:@"{localaddress}"
                                         withString:host.localAddress ?: @""];
    url = [url stringByReplacingOccurrencesOfString:@"{remoteaddress}"
                                         withString:host.externalAddress ?: @""];

    NSURL* requestUrl = [NSURL URLWithString:url];
    if (requestUrl == nil) {
        Log(LOG_W, @"Invalid HTTP wake URL: %@", url);
        return;
    }

    // Redact query params for logging
    NSURLComponents* components = [NSURLComponents componentsWithURL:requestUrl resolvingAgainstBaseURL:NO];
    if (components.query != nil) {
        components.query = @"***";
    }
    Log(LOG_I, @"Sending HTTP wake request to %@", components.URL);

    NSURLSessionConfiguration* config = [NSURLSessionConfiguration defaultSessionConfiguration];
    config.timeoutIntervalForRequest = 10.0;
    config.timeoutIntervalForResource = 10.0;

    NSURLSession* session = [NSURLSession sessionWithConfiguration:config];
    NSURLRequest* request = [NSURLRequest requestWithURL:requestUrl];

    NSURLSessionDataTask* task = [session dataTaskWithRequest:request
        completionHandler:^(NSData* data, NSURLResponse* response, NSError* error) {
            if (error != nil) {
                Log(LOG_W, @"HTTP wake failed: %@", error.localizedDescription);
            } else {
                NSHTTPURLResponse* httpResponse = (NSHTTPURLResponse*)response;
                Log(LOG_I, @"HTTP wake response: %ld", (long)httpResponse.statusCode);
            }
        }];
    [task resume];
}

// Rename existing implementation
+(void) wakeHostViaWol:(TemporaryHost*)host {
    // ... existing WOL implementation
}
```

### Step 4: UI - Context Menu (MainFrameViewController.m)

**Add "Configure Wake" option in `hostLongClicked:`:**

```objc
// Add after existing menu options
UIAlertAction* configureWakeAction = [UIAlertAction
    actionWithTitle:NSLocalizedString(@"Configure Wake", nil)
    style:UIAlertActionStyleDefault
    handler:^(UIAlertAction* action) {
        [self showConfigureWakeDialog:host];
    }];
[alertController addAction:configureWakeAction];
```

### Step 5: UI - Configuration Dialog (MainFrameViewController.m)

```objc
- (void)showConfigureWakeDialog:(TemporaryHost*)host {
    UIAlertController* alert = [UIAlertController
        alertControllerWithTitle:[NSString stringWithFormat:
            NSLocalizedString(@"Configure Wake: %@", nil), host.name]
        message:NSLocalizedString(@"Enter HTTP Wake URL or choose Wake-on-LAN", nil)
        preferredStyle:UIAlertControllerStyleAlert];

    // Add text field for HTTP URL
    [alert addTextFieldWithConfigurationHandler:^(UITextField* textField) {
        textField.placeholder = @"https://wakeonlan.your-tailnet.ts.net/wake?mac=...";
        textField.text = host.httpWakeUrl;
        textField.keyboardType = UIKeyboardTypeURL;
        textField.autocapitalizationType = UITextAutocapitalizationTypeNone;
    }];

    UIAlertAction* wolAction = [UIAlertAction
        actionWithTitle:NSLocalizedString(@"Use Wake-on-LAN", nil)
        style:UIAlertActionStyleDefault
        handler:^(UIAlertAction* action) {
            host.wakeMethod = WakeMethodWOL;
            host.httpWakeUrl = nil;
            [[DataManager sharedManager] updateHost:host];
        }];

    UIAlertAction* httpAction = [UIAlertAction
        actionWithTitle:NSLocalizedString(@"Use HTTP Wake", nil)
        style:UIAlertActionStyleDefault
        handler:^(UIAlertAction* action) {
            NSString* url = alert.textFields.firstObject.text;
            if (url.length > 0) {
                host.wakeMethod = WakeMethodHTTP;
                host.httpWakeUrl = url;
                [[DataManager sharedManager] updateHost:host];
            }
        }];

    UIAlertAction* cancelAction = [UIAlertAction
        actionWithTitle:NSLocalizedString(@"Cancel", nil)
        style:UIAlertActionStyleCancel
        handler:nil];

    [alert addAction:wolAction];
    [alert addAction:httpAction];
    [alert addAction:cancelAction];

    [self presentViewController:alert animated:YES completion:nil];
}
```

### Step 6: Localization (Localizable.strings)

```
"Configure Wake" = "Configure Wake";
"Configure Wake: %@" = "Configure Wake: %@";
"Enter HTTP Wake URL or choose Wake-on-LAN" = "Enter HTTP Wake URL or choose Wake-on-LAN";
"Use Wake-on-LAN" = "Use Wake-on-LAN";
"Use HTTP Wake" = "Use HTTP Wake";
```

## Testing Strategy

1. **Backward compatibility**: Existing hosts should default to WOL with no UI changes
2. **Serialization**: Verify settings persist across app restarts
3. **Placeholder expansion**: Test {mac}, {localaddress}, {remoteaddress} substitution
4. **HTTP errors**: Test timeout, connection refused, 404, 500 responses (check logs)
5. **Local testing**: Use a simple HTTP server:
   ```bash
   python3 -m http.server 8080
   # Configure URL: http://localhost:8080/wake?mac={mac}
   ```

## Notes

- Uses a 10-second timeout for HTTP requests
- URL query parameters and credentials should be redacted in logs
- The wake method is per-host, allowing different hosts to use different methods
- HTTP wake uses a simple GET request with no authentication (relies on network-level security like Tailscale)
- Core Data migration should be lightweight (additive attributes only)
