This transaction generates and outputs details for a list of new accounts. This can be useful for re-creating a list of required accounts for your applications.

## Requirements
The following will be required:
- Local code with sdk package installed only (e.g. npm install after downloading the code)
- This code runs under Node JS (and has the "npm start" script command already configured)

## Getting Started
To use the Generate Account script: 
- Update the package.json file (at line 12) to call the generate_accounts.js file: `"start": "node generate_accounts.js"`

## Notes
The following are worth noting:
- The account and associated keys are only ever output in the terminal and not stored anywhere. Please store them somewhere safe!

## References: 
The following materials were referenced / used in creating this code: 
- https://docs.hedera.com/hedera/sdks-and-apis/sdks/accounts-and-hbar/create-an-account
