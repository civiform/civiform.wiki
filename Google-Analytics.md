CiviForm supports usage of Google Analytics through our `MEASUREMENT_ID` deployment variable. This enables deployed instances to see and analyze information about site traffic. If you're interested in playing around with Google Analytics, ping Rocky to get access to the account for our staging site.

## Setup Google Analytics (GA) on a deployed instance

1. Ping Rocky to get added to our GA account
2. Once inside GA, click the gear icon in the lower left corner to enter the settings menu
3. Click the "+ Create" dropdown in the upper right corner and select "Property"
4. Paste in the url for the site as the "Property name" and click "Next"
5. Fill in the other property details (values don't really matter)
6. For "Choose a platform" select "Web"
7. Paste in the website url, enter something meaningful for "Stream name", make sure "Enhanced measurement" is toggled on, and click "Create and Continue"
8. GA will suggest javascript to embed in our site, all we need from this is the GA tag id which is the value starting with `G-` after the `js?` query param

```
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=[GA tag id here]"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-PZGHYG1Y4D');
</script>
```
9. Copy the GA tag id and keep this page open while you add it to the deploy config for the site you are working on
10. Add `MEASUREMENT_ID=[GA tag id value]` to the deploy config for the demo site you're working on ([staging instance example](https://github.com/civiform/civiform-staging-deploy/blob/b739579ee0ae3c53d41df4c17dc1a05d5b3560fa/aws_staging_civiform_config.sh#L159)) and commit it to a branch
11. Deploy the site from your branch using the [AWS Demo Deploy](https://github.com/civiform/civiform-staging-deploy/actions/workflows/aws_deploy_demo.yaml) action. Be sure to select the branch and the site you want to deploy to from the "Run workflow" dropdown.
<img width="395" height="367" alt="image" src="https://github.com/user-attachments/assets/bf7a0da1-6035-47b0-b49c-025a0ed90da3" />

12. After the site has successfully deployed, navigate back to your GA window and click "Test installation" which should still be in the upper right hand corner. If everything is hooked up correctly, you should receive a success message!
13. Close the drawer and click "Next" on the main page
14. Click "Continue to Home" to go to your GA dashboard!

## Helpful Reports

A dashboard for page views is created out of the box. Please add more helpful views here as you uncover them!

### Outbound clicks (helpful for measuring use of external programs)

1. In the left sidebar, click Explore > select the Blank template.
2. Name your report (e.g., "Outbound Link Clicks").
3. In the "Variables" column, find the Dimensions section and click the + icon.
4. Search for and import the following dimensions: Event name, Link URL, Link domain, and Outbound.
5. In the "Variables" column, find the Metrics section and click the + icon.
6. Search for and import the Event count metric.
7. In the "Tab settings" column, drag the Link URL dimension into the Rows section.
8. Drag the Event count metric into the Values section.
9. Add a Filter to show only outbound clicks: Drag the Event name dimension into the "Filters" section, select the condition "exactly matches", type click, and click Apply.
10. Add another Filter: Drag the Outbound dimension into the "Filters" section, select "exactly matches", type true, and click Apply.