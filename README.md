# Instance Configuration via Theme Builder

## Overview
This repository demonstrates how a ServiceNow administrator configures a Development instance to visually distinguish it from other environments. The focus is on applying branding, setting environment indicators, and validating system properties to support safe and effective development work.

The implementation reflects a real-world scenario where administrators configure a Development instance to reduce risk, improve clarity, and ensure users can easily identify the environment they are working in.

## Use Case
An organization maintains multiple ServiceNow environments, including Development, Test, and Production. To prevent configuration errors and reduce the risk of changes being made in the wrong environment, the Development instance must be clearly labeled and visually identifiable.

As part of this setup, administrators apply a custom theme, update the company name, modify the browser tab label, and verify relevant system properties. These steps help ensure consistency, improve usability, and reinforce best practices for environment management.

This project simulates the initial configuration tasks performed by a ServiceNow administrator when preparing a Development instance for active use.

## Features
- Custom instance branding using Theme Builder
- Visual identification of a Development environment
- Company record configuration
- Browser tab labeling for environment awareness
- System property review and validation

## Technologies Used
- ServiceNow Platform
- Theme Builder
- Now Experience Framework
- System Properties
- User Administration

## Implementation Walkthrough

### Objective
Configure a ServiceNow Development instance with clear visual and functional indicators to support safe development and testing activities.

### Step 1: Create a Custom Theme
The Theme Builder was accessed to begin configuring a custom theme for the instance.

Navigation path:
- All > Now Experience Framework > Themes > Theme Management > Theme Builder

A new theme named **Cloud Dimensions** was created to represent the organization’s branding.

### Step 2: Configure Theme Colors and Typography
The theme was configured with the following settings:
- Primary brand color set to **#0B4653**
- No secondary or additional colors added
- Neutral color left at the default value
- Font set to **Lato**
- Corner shape set to **More rounded**

Selections were reviewed before creating the theme.

### Step 3: Upload Company Logo
The **Cloud Dimensions** logo was uploaded as part of the theme configuration to reinforce branding across the platform.
Once the logo was attached, the configuration process continued.

<img width="1908" height="715" alt="Screen Shot 2026-01-29 at 12 55 49 PM" src="https://github.com/user-attachments/assets/0bf43c6d-5852-4a85-a854-c378b4abdbdc" />

### Step 4: Publish and Set the Theme as Default
After reviewing the theme:
- The theme was published
- The **Cloud Dimensions** theme was marked as the default theme
This allowed the theme to be applied across the instance.
<img width="1876" height="633" alt="Screen Shot 2026-01-29 at 1 31 47 PM" src="https://github.com/user-attachments/assets/0c65c7c5-4de1-4f61-b4a6-76cd3c8857c8" />


### Step 5: Verify Theme Application
The instance was refreshed to confirm that:
- The new theme was visible
- Branding and colors were applied correctly
- The Development label appeared in the header
<img width="1910" height="376" alt="Screen Shot 2026-01-29 at 1 35 49 PM" src="https://github.com/user-attachments/assets/ef64bd11-8b69-4d81-81d3-11ff225eb184" />

### Step 6: Update the Company Name
The Company record was updated to reflect the organization name.

Navigation path:
- All > User Administration > Companies

The Company name was updated to **Cloud Dimensions**, and the record was saved to ensure it appeared correctly throughout the platform.

### Step 7: Update the Browser Tab Label
The browser tab label was modified to clearly identify the Development environment.

Navigation path:
- All > System Properties > Basic Configuration

The **Browser tab title** property was updated to include **CD DEV**, and the changes were saved.

This ensured the Development label appeared in the browser tab and contextual app pill.

<img width="1910" height="486" alt="Screen Shot 2026-01-29 at 1 46 35 PM" src="https://github.com/user-attachments/assets/f8e14656-7b87-42ac-b201-0381f97aaf7b" />

### Step 8: Favorite Key Configuration Pages
Key configuration pages were added to Favorites to improve administrative efficiency, including:
- System Configuration
- System Properties (ALL)

Favorites were customized with icons and colors for easier identification.

### Step 9: Review System Properties
The full list of system properties was accessed to confirm platform configuration settings.

Navigation path:
- Filter navigator: `sys_properties.list`

The **glide.ui.polaris.experience** property was reviewed to understand how Next Experience Unified Navigation is enabled within the instance.

### Step 10: Validate Configuration via Impersonation
Impersonation was used to validate the instance configuration from an end-user perspective.

**User**
- Name: Terrance Nimmer

Verification included:
- Confirming the instance image displayed the Cloud Dimensions logo
- Verifying the DEV label appeared in the browser tab
- Ensuring the overall look and feel matched expectations
  
Impersonation was ended after validation.

<img width="1897" height="312" alt="Screen Shot 2026-01-29 at 1 58 40 PM" src="https://github.com/user-attachments/assets/266c454e-fc86-4826-ba19-a020416fd992" />

## Lessons Learned
- Clear environment labeling helps prevent configuration errors
- Theme Builder provides a structured way to apply branding in ServiceNow
- Browser tab labels and visual indicators improve environment awareness
- System properties play a critical role in platform behavior
- Validation through impersonation ensures configurations work as intended
