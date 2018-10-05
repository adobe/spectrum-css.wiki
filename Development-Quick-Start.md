## 1. Clone the repositories

```
mkdir ~/repos
cd ~/repos
git clone git@git.corp.adobe.com:Spectrum/spectrum-css.git
git clone git@git.corp.adobe.com:React/react-spectrum.git
```

### 2. Set up npm environment

```
echo "@spectrum:registry=https://artifactory.corp.adobe.com:443/artifactory/api/npm/npm-spectrum-release/" >> ~/.npmrc;
echo "@a4u:registry=https://artifactory.corp.adobe.com:443/artifactory/api/npm/npm-a4u-release-local/" >> ~/.npmrc;
echo "@react:registry=https://artifactory.corp.adobe.com:443/artifactory/api/npm/npm-react-release/" >> ~/.npmrc;
```

### 3. Install dependencies and link the projects

```
cd ~/repos/spectrum-css
npm install -g gulp-cli
npm install
npm link
cd ~/repos/react-spectrum
npm install
npm link @spectrum/spectrum-css
```

### 4. Start developing in Spectrum CSS

```
cd ~/repos/spectrum-css
gulp dev-heavy
```

Note that, if you're only developing in Spectrum CSS and not testing in React Spectrum at the same time, you can use `gulp dev` for faster development (changes appear in browser in 4 seconds instead of 12).

Your browser will open up, and the page will refresh whenever you make changes in Spectrum CSS.

### 5. Start developing in React Spectrum

```
cd ~/repos/react-spectrum
make run
```

Visit http://localhost:9002, and the page will refresh whenever you make changes Spectrum CSS or React Spectrum.