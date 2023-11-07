Pretext: Ideally we have a single ML model that can forecast all USGS stations. We don't want to pay for fancy training and hosting 3rd party services

Steps
1. GitHub Artifact produces a Onnx model
2. Github actions bumps the version based on latest release version
3. Github actions creates new release with bumped version
4. iOS app finds new latest release 
