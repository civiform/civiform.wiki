# Alert

<aside>
💡

> An alert appears when I need help or when something has changed. It may be time-sensitive.
The Alert component distinguishes important information or errors that wouldn't normally appear in a layout or template. They may blend into or disrupt a user's workflow. Disruptive notices are most effective if used sparingly and appear after user interaction.

## Details

Extends: USWDS Alert component
Customization: n/a

## Examples
# Alert

<aside>
💡

An alert appears when I need help or when something has changed. It may be time-sensitive.

</aside>

The Alert component distinguishes important information or errors that wouldn't normally appear in a layout or template. They may blend into or disrupt a user's workflow. Disruptive notices are most effective if used sparingly and appear after user interaction.

## Details

Extends: USWDS Alert component
Honeycrisp: Notice atom
Customization: Design tokens and Styles
Modifier: .cfa-alert
More details

## Examples

<iframe style="border: 1px solid rgba(0, 0, 0, 0.1);" width="800" height="450" src="https://embed.figma.com/design/RmhVJCLgAKWGENJLWWAtNS/CiviForm%3A-Components%2C-Styles?node-id=5596-21838&m=dev&embed-host=share" allowfullscreen></iframe>

### When to use
* ..
* ..
### When not to use
* ..
* ..
### Usability
* ..
* ..
### Content Guidelines
* ..
* ..
### Accessibility Notes
* We want screen reader users to know when there is an alert.  We considered using `role="status"` or `role="alert"` aria-live regions, but announcements are only recommended when there is a change in the page content.  In our case, the alert banners are part of the initial state of the page when it is loaded.  If we wanted aria live to have an effect, we would need to make the banner appear dynamically at some point after the page has already loaded.  This would interrupt the screen reader and redirect it to the alert, which can be confusing to screen reader users.  Instead, we will highlight the importance of the alert message by adding some screen-reader-only text at the beginning of the banner.  For info alerts, the text is: "For your information".  For success alerts, the text is: "Success!".  This text is a screen reader substitute for the info or checkmark icon at the beginning of the banner.
* ..
### When to use something else
* ..
* ..