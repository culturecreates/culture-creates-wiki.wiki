# Steps to restore Capacitor server code and data from snapshots

1. Put a maintenance page for the Capacitor front-end (http://capacitor.culturecreates.com) running on Heroku.
    1. Login to Heroku
    1. Select “capacitor-frontend” App
    1. Click on the settings tab
    1. Toggle on Maintenance Mode
1. Login to Lightsail
1. Select the instance (production_server*) which needs to be restored from snapshots.
1. Choose the 'Snapshots' tab to view the list of snapshots.
1. Select the snapshot to restore from the list of snapshots.
1. Click on the menu button (3 dots) of the selected snap shot and clickon 'Create new instance' from the list of dropdowns.
1. Select instance configuration(preferably same as thesnapshot source).
1. Configure name for the new instance under the option'Identify your instance'.
1. Click on "Create Instance" button at the bottom ofthe page.
1. The above step will create a new instance and redirects to the lightsail homepage. (Wait for a few seconds for the new instance.)
1. Attach static IP of previous production instanceto the new instance.
   1. On Lightsail home page (https://lightsail.aws.amazon.com/) choose Networking tab.
   1. From the list of static IPs, choose the staticIP attached to the previous instance.
   1. Detach the static IP from the previous production instance by clicking on "Detach" option.
   1. Attach the static IP to the new production server by selecting the instance name from the dropdown under "Attach to an instance".

1. **Turn on snapshots** for the new instance.
1. Remove the Maintenance Page on Heroku
1. Smoke test
1. When all looks good, stop and delete the old Lightsail instance to prevent extra billing.