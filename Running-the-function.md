<details>
  <summary>Extra steps if your Execution Policy is RemoteSigned or AllSigned</summary>
  If your organisation requires scripts to be digitally signed, you must do this before you run the function otherwise you will see an error and the script will not execute.
  1. Run `Set-ExecutionPolicy Bypass -Scope Process`
  1. Run all of the below commands in the **same window** that you ran the above command in.
</details>

1. Create a CSV file containing your users and their desired roles. The first line must be the headers `email,role`, for example:
   ```
   email,role
   jbloggs@example.com,owner
   user@example.com,member
   ```
1. Run `Import-TeamsUsers -File <FILE>`, where `<FILE>` is the full path to the CSV file.