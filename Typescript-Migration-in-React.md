Good source: https://www.technigo.io/explained/convert-react-javascript-to-typescript (Author: Joanna Philips)
## Step 1
<img width="744" alt="Screenshot 2025-01-21 at 1 09 41 pm" src="https://github.com/user-attachments/assets/2443ced7-381e-499b-80cf-32ba643564ea" />

## Step 2
<img width="717" alt="Screenshot 2025-01-21 at 1 10 08 pm" src="https://github.com/user-attachments/assets/735d0307-a2ac-4a56-8bdb-ac8bf8f16e4f" />

<img width="781" alt="Screenshot 2025-01-21 at 1 10 15 pm" src="https://github.com/user-attachments/assets/1ad590e3-2f1b-464c-971e-2dacd1010763" />

## Step 3
Rename js files to **tsx** files. 
<img width="759" alt="Screenshot 2025-01-21 at 1 11 14 pm" src="https://github.com/user-attachments/assets/05e6533f-627c-4682-9d6f-02bebc81c9c1" />

## Step 4
Additional configuration in the tsconfig.json file. 
<img width="900" alt="Screenshot 2025-01-21 at 1 12 48 pm" src="https://github.com/user-attachments/assets/fc828913-6ace-490c-a434-24556353b579" />

- resolveJsonModule allows Json files to be analysed for their types
- allowImportingTsExtensions allows ts (and tsx) files to be imported for their functions, classes, etc
- noEmit is a dependency for allowImportingTsExtensions to work.

## Step 5
Ensure the typescript version in the package.json file is suitable for the react-scripts version. I had a problem where **npm i** wouldnt play nice because the latest version of typescript was not compatible with the latest reacts-script version.

At the time of writing this the latest reacts-script version is 5.0.1 which supports 3.9.2 typescript but the latest version of typescript is 5.7.3

- From [stack overflow](https://stackoverflow.com/questions/75924189/typescript-version-not-playing-nicely-with-react-scripts-and-ts-loader-version) (Question from Amrita Venkatraman; Comment Answer by Chris B.)
<img width="541" alt="Screenshot 2025-01-21 at 1 16 45 pm" src="https://github.com/user-attachments/assets/389b410f-5e93-4dd7-a186-f3ee35003afb" />

The error I got looked similar to what you see below (This [Stack Overflow](https://stackoverflow.com/questions/73947289/npm-err-code-eresolve-npm-err-eresolve-could-not-resolve-when-i-ran-npm-insta) post; question by michy David)
<img width="599" alt="Screenshot 2025-01-21 at 1 20 16 pm" src="https://github.com/user-attachments/assets/911565ad-0f71-4961-8e94-88fde5beb3a7" />


