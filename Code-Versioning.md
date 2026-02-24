If you are submitting a Pull Request to fix a **critical** issue,  you will be required to bump the version by a minor (Checkout [Semver](https://semver.org/) for more information).  For this project, we use a NPM library called [AppVersion](https://www.npmjs.com/package/appversion).  To bump the version, use the following command:

:whale: <sub>Docker</sub>
```
./vendor/bin/sail npm run apv -- update patch|minor|major
```

:pencil2: <sub>Existing Environment</sub>
```
npm run apv -- update patch|minor|major
```