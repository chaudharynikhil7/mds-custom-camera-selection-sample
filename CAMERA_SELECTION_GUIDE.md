# Guide: Customizing Camera Selection in Dynamsoft Document Scanner

This guide explains how to modify the camera selection logic in the Dynamsoft Document Scanner (MDS) package to meet your specific use case.

## Overview

By default, MDS selects the first available camera. However, you may need to:

- Select the rear camera on mobile devices
- Select a specific camera by name or ID
- Allow users to choose their preferred camera
- Implement custom camera selection logic

## Step-by-Step Instructions

### Step 1: Clone the Repository

1. Open your terminal or command prompt
2. Navigate to your desired directory:

   ```bash
   cd C:\Users\YourUsername\Documents\Projects
   ```

3. Clone the repository from GitHub:

   ```bash
   git clone https://github.com/Dynamsoft/document-scanner-javascript.git
   ```

4. Navigate into the cloned directory:
   ```bash
   cd document-scanner-javascript
   ```

### Step 2: Install Dependencies

Install all required npm packages:

```bash
npm install
```

This will install:

- TypeScript compiler
- Rollup bundler
- Dynamsoft Capture Vision dependencies
- All other development dependencies

### Step 3: Locate the Camera Selection Code

The camera selection logic is located in:

**File:** `src/DocumentScanner.ts`

**Method:** `initializeDCVResources()` (around line 620-635)

**sample code which I edited to select second camera:**

```typescript
let cameras = await this.resources.cameraEnhancer.getAllCameras();
if (cameras.length) {
  await this.resources.cameraEnhancer.selectCamera(cameras[1]);
}
console.log("cameras ", cameras);
```

### Step 4: Modify the Camera Selection Logic

Open `src/DocumentScanner.ts` in your code editor and navigate to the `initializeDCVResources()` method.

#### Option A: Select First Camera (Default Behavior)

```typescript
let cameras = await this.resources.cameraEnhancer.getAllCameras();
if (cameras.length) {
  await this.resources.cameraEnhancer.selectCamera(cameras[0]); // First camera
}
```

#### Option B: Select Rear Camera

```typescript
let cameras = await this.resources.cameraEnhancer.getAllCameras();
if (cameras.length) {
  // Try to find rear camera, fallback to first camera
  const rearCamera = cameras.find(
    (camera) => camera.label.toLowerCase().includes("back") || camera.label.toLowerCase().includes("rear")
  );
  await this.resources.cameraEnhancer.selectCamera(rearCamera || cameras[0]);
}
```

#### Option C: Select Camera by Specific Label

```typescript
let cameras = await this.resources.cameraEnhancer.getAllCameras();
if (cameras.length) {
  // Select camera by specific name
  const preferredCamera = cameras.find((camera) => camera.label.includes("Your Camera Name"));
  await this.resources.cameraEnhancer.selectCamera(preferredCamera || cameras[0]);
}
```

#### Option D: Select Last Available Camera

```typescript
let cameras = await this.resources.cameraEnhancer.getAllCameras();
if (cameras.length) {
  await this.resources.cameraEnhancer.selectCamera(cameras[cameras.length - 1]);
}
```

### Step 5: Build the Modified Package

After making your changes, build the package:

#### Development Build (Faster, Not Minified)

```bash
npm run build
```

#### Production Build (Minified, Optimized)

```bash
npm run build:production
```

The build process will:

1. Compile TypeScript to JavaScript
2. Bundle the code using Rollup
3. Generate output files in the `dist/` folder:
   - `dds.bundle.js` (UMD format for `<script>` tags)
   - `dds.bundle.esm.js` (ES Module format for `import` statements)
   - `dds.bundle.d.ts` (TypeScript type definitions)
   - `document-scanner.ui.xml` (UI configuration)

### Step 6: Test Your Changes Locally

1. Start the local development server:

   ```bash
   npm run serve
   ```

2. Open your browser and navigate to:

   ```
   http://localhost:8181/samples/hello-world.html
   ```

3. Before testing, update your license key in `samples/hello-world.html`:

   - Find `"YOUR_LICENSE_KEY_HERE"`
   - Replace with your actual license key

4. Test the camera selection:
   - Allow camera permissions
   - Verify the correct camera is selected
   - Check the browser console for the cameras array log
   - Test on different devices (desktop, mobile) if possible

### Step 7: Copy Build Files to Your Application

Once you've verified the changes work correctly, copy the built files to your application:

#### If Using Script Tags (UMD):

Copy these files to your project:

```
dist/dds.bundle.js
dist/document-scanner.ui.xml
```

In your HTML:

```html
<script src="path/to/dds.bundle.js"></script>
<script>
  const documentScanner = new Dynamsoft.DocumentScanner({
    license: "YOUR_LICENSE_KEY_HERE",
    // Add preferredCameraIndex if you implemented Option E
    preferredCameraIndex: 1, // Select second camera
  });
</script>
```

#### If Using ES Modules (Import):

Copy these files to your project:

```
dist/dds.bundle.esm.js
dist/dds.bundle.d.ts
dist/document-scanner.ui.xml
```

In your JavaScript/TypeScript:

```typescript
import { DocumentScanner } from "./path/to/dds.bundle.esm.js";

const documentScanner = new DocumentScanner({
  license: "YOUR_LICENSE_KEY_HERE",
  // Add preferredCameraIndex if you implemented Option E
  preferredCameraIndex: 1, // Select second camera
});
```

#### If Installing as npm Package:

1. Update the version in `package.json`
2. Publish to npm or install locally:

   ```bash
   npm pack
   # This creates a .tgz file that you can install in your project
   ```

3. In your application:
   ```bash
   npm install path/to/dynamsoft-document-scanner-1.4.0.tgz
   ```

### Step 8: Update Your Application Code

If you're using the package in your application, no code changes are needed unless you implemented the dynamic camera selection (Option E).

For Option E, update your initialization code:

```javascript
const documentScanner = new Dynamsoft.DocumentScanner({
  license: "YOUR_LICENSE_KEY_HERE",
  preferredCameraIndex: 1, // 0 = first camera, 1 = second camera, etc.
  // ... other config options
});

const result = await documentScanner.launch();
```

## Camera Object Structure

Each camera object in the `cameras` array has the following structure:

```typescript
{
  deviceId: string; // Unique identifier for the camera
  label: string; // Human-readable camera name (e.g., "Front Camera", "Back Camera")
  _checked: boolean; // Internal flag used by the camera enhancer
}
```

Example console output:

```javascript
cameras: [
  {
    deviceId: "6348fdb74a51710c9f1e6a150f7dc563749b26b42b2d460c96466932e3fd694b",
    label: "Pixel 10 Pro (Windows Virtual Camera)",
    _checked: false,
  },
  {
    deviceId: "072e02cbebad506d493bb7f89267b6a7f122e98aa14a615356d5cd4ecb06a9f5",
    label: "Integrated Camera (13d3:5419)",
    _checked: false,
  },
];
```

## Common Use Cases

### Mobile Document Scanning

Use the rear camera for better document capture quality:

```typescript
const rearCamera = cameras.find(
  (camera) => camera.label.toLowerCase().includes("back") || camera.label.toLowerCase().includes("rear")
);
await this.resources.cameraEnhancer.selectCamera(rearCamera || cameras[0]);
```

### Desktop with External Webcam

Select a specific external camera:

```typescript
const externalCamera = cameras.find((camera) => camera.label.includes("USB") || camera.label.includes("External"));
await this.resources.cameraEnhancer.selectCamera(externalCamera || cameras[0]);
```

### User-Selectable Camera

Provide a dropdown in your UI and use the selected index:

```typescript
// In your config
preferredCameraIndex: userSelectedIndex;
```

## Troubleshooting

### Build Errors

- Ensure all dependencies are installed: `npm install`
- Clear the `dist/` folder and rebuild
- Check TypeScript errors: `npx tsc --noEmit`

### Camera Not Switching

- Verify cameras array has multiple cameras: `console.log(cameras)`
- Check browser permissions (must allow camera access)
- Test on actual devices (some simulators have limited camera support)

### Type Errors

- If you added `preferredCameraIndex`, ensure you updated the `DocumentScannerConfig` interface
- Run `npm run build` to regenerate type definitions

## Additional Resources

- [MDS Documentation](https://www.dynamsoft.com/mobile-document-scanner/docs/web/)
- [Dynamsoft Camera Enhancer API](https://www.dynamsoft.com/camera-enhancer/docs/web/programming/javascript/)
- [GitHub Repository](https://github.com/Dynamsoft/document-scanner-javascript)

## Summary

1. **Clone** the repository from GitHub
2. **Install** dependencies with `npm install`
3. **Modify** `src/DocumentScanner.ts` in the `initializeDCVResources()` method
4. **Build** with `npm run build` or `npm run build:production`
5. **Test** locally with `npm run serve`
6. **Copy** the `dist/` files to your application
7. **Deploy** your application with the custom camera logic

Your customers can now select the appropriate camera for their specific use case!
