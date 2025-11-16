# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Source code made publicly available (October 2021)
- Documentation and guides for iOS SDK
- Xcode shared data configuration

### Changed
- Updated OpenCV dependency from 2.x.x to 4.x.x
- Renamed TCOpenCV module to TCCore
- Changed TCCore from static to dynamic library
- Updated installation instructions in README

### Fixed
- Bug fix for issue #48
- Added safety check to prevent crashes when `self.times` array is empty in Utils
- Added backward compatibility support for OpenCV version 2.x.x

## [3.1] - 2017-11-09

### Added
- iPhone X adaptation and support

### Changed
- Updated README with improved documentation

## [2.1] - 2017-03-07

### Added
- Initial SDK release
- Quick Select tool for smart object selection
- Hair Brush tool for natural hair/fur selection
- Regular Brush tool with adjustable size, hardness and opacity
- TCMaskView component for image masking
- TCMask class for mask processing and manipulation
- Swift and Objective-C support
- iPad support with auto layout
- Customizable UI styling and localization
- MIT License

### Features
- Smart edge detection algorithm for Quick Select
- High-quality hair/fur selection algorithm
- Layer mask capabilities for image manipulation
- Image cutout functionality
- Multiple example projects in Swift and Objective-C
- CocoaPods support

[unreleased]: https://github.com/TinyCrayon/TinyCrayon-iOS-SDK/compare/v3.1...HEAD
[3.1]: https://github.com/TinyCrayon/TinyCrayon-iOS-SDK/compare/v2.1...v3.1
[2.1]: https://github.com/TinyCrayon/TinyCrayon-iOS-SDK/releases/tag/v2.1
