This transaction generates and outputs new key pairs for: 'Admin Key', 'Supply Key', 'Pause Key', 'Freeze Key', and 'Wipe Key'.

## Requirements
The following will be required:
- Local code with sdk package installed only (e.g. npm install after downloading the code)
- This code runs under Node JS (and has the "npm start" script command already configured)

## Getting Started
To use the Generate Key script: 
- Update the package.json file (at line 12) to call the generate_keys.js file: `"start": "node generate_keys.js"`

## Notes
The following are worth noting:
- The keys are only ever output in the terminal and not stored anywhere. Please store them somewhere safe!

## References: 
The following materials were referenced / used in creating this code: 
- https://docs.hedera.com/guides/docs/sdks/keys/generate-a-mnemonic-phrase
