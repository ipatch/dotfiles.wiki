# How to Contribute?

If you so desire to contribute to the development of KegCop, follow the steps listed below.

## Steps
1. Fork the repo, click the little fork button in the upper right hand corner of the project page.

2. After you have forked, clone the repo with the following command,<br />
```
git clone --depth=14 <urlOfForkedRepo>
```
3. After cloning the project to your local disk then, install cocoapods.<br />
```
sudo gem install cocoapods
```

4. After installing cocoapods run the following commands in the root of the project.<br />
```
pod setup
```
```
pod install
```
5. Your then going to want to open the `KegCop.xcworkspace` to start working on the KegCop project in Xcode.