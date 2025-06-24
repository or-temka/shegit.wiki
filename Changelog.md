# v1.0

## 1.3.0

**June 23, 2025**

### 🚀 Features

#### New functions

- "Operations" category:

  - `mergeObjects`

- "Util" category:

  - `isNumber`
  - `isString`
  - `isBoolean`
  - `isArray`
  - `isPlainObject`
  - `isNull`
  - `isNaN`
  - `isDate`
  - `isSymbol`
  - `isFunction`

### 📝 Documentation

- Update `README.md` file for npm

## 1.2.0

**March 9, 2025**

### 🚀 Features

#### New functions

- "Operations" category:

  - `deepCopy`
  - `compareObjects`
  - `chunkArray`
  - `mapObjectKeys`
  - `getRandomValue`
  - `isEmpty`

- "Util" category:

  - `delay`

- "String" category:

  - `capitalizeFirstLetter`
  - `toSnakeCase`
  - `toCamelCase`


## v1.1.0

**February 10, 2025**

### 🚀 Features

#### New functions

- "Operations" category:

  - `resolveValue`
  - `resolveFunction`
  - `resolveMap`
  - `resolveSet`
  - `resolveDate`
  - `resolveObject`
  - `resolveArray`
  - `resolveString`
  - `resolveBoolean`
  - `resolveNumber`

- "Util" category:

  - `noop`

- "Math" category:

  - `absoluteFloor`

- "Color" category:

  - RGB color:

    - `rgbObjToString`
    - `rgbStringToObj`

  - HSV color:

    - `rgbObjToHsvObj`
    - `hsvObjToRgbObj`
    - `hsvStringToObj`
    - `hsvArrayToObj`
    - `hsvObjToString`
    - `hsvObjToArray`

  - HEX color:  

    - `hexStringToRgbObj`
    - `rgbObjToHexString`

  - CMYK color:

    - `rgbObjToCmykObj`
    - `cmykObjToRgbObj`
    - `cmykStringToObj`
    - `cmykObjToString`
    - `cmykArrayToObj`
    - `cmykObjToArray`

#### Updated functions

- `toColor` function.
  - Added support color formats: HEX, CMYK, HSV.
  - Strings support - including for RGB, HEX, CMYK, HSV.

#### And more

- added `VERSION` variable

### 🐛 Bug fix

- Fixed problem with `null` value for `toColor`, `rgbObjToArray`, `rgbArrayToObj` functions

### 📝 Documentation

- Added `README.md` file for npm


## v1.0.3

**November 28, 2024**

### Documentation

- Added Documentation for russian language

### Fixes

- Updated types for Type Script for functions: `toColor`, `rgbArrayToObj`

## v1.0.2

**November 4, 2024**

### Features

- prev functions to new packages ([#64](https://github.com/or-temka/shegit/pull/64)):
  - `@shegit/rgb-array-to-obj` (rgbArrayToObj orig func)
  - `@shegit/to-color` (toColor orig func)

### Documentation

- Added README for developers

### Fixes

- edited `toColor` function:
  - changed link for rgbArrayToColor to dependence from `@shegit/rgb-array-to-obj`


## v1.0.1

**October 24, 2024**

- Added `_.rgbArrayToObject`: convert rgb array to object
- Added `_.toColor`: convert any color to any color