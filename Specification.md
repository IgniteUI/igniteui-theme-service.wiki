# Ignite UI Theme Service Specification

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
4. [Functionality](#functionality)
5. [Test Scenarios](#test-scenarios)
6. [References](#references)

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Stefan Ivanov  | July 8, 2019      | Initial draft           |
| 0.2       | Deyan Kamburov | August 6, 2019      | Parameters for Widget API service |


- [ ] Simeon Simeonoff | Date:
- [ ] Konstantin Dinev | Date:


## <a name='overview'>2. Overview</a>
The Theming Service is used to **create, edit, manage and consume** themes in your Angular apps built with Ignite UI for Angular. Each theme can be configured and modified to reflect stylistic product characteristics related to color, typography, rounding and elevations (shadows).

## <a name='user-stories'>3. User Stories</a>

As an end user:
- I want to be able to set the overarching theme style
- I want to be able to set the palette colors: primary, secondary, surface, error, warn, success, info
- I want to be able to set the typography: font family, font size, font width, character spacing, line height
- I want to be able to set the rounding as a means to control the shape of components and elements they use
- I want to be able to set how the 24 preset elevations are used by the different components
- I want to be able to choose whether to create a theme for modern browsers or with legacy support for IE
- I want to be able to exclude certain components from the theme that I won't be using in my layout in order to have optimal size of the theme
- I want to be able to download a theme in CSS format
- I want to be able to download a theme in SASS format
- I want to be able to consume a description of the theme e.g. for my Sketch/XD plugin
- I want to be able to access all the themes I have created in the cloud
- I want to be able to copy/duplicate a theme in my cloud space
- I want to be able to edit/modify a theme in my cloud space
- I want to be able to share themes with fellow developers/designers
- I want to configure themes and hand them off to developers to use in the app

## <a name='Functionality'>4. Functionality</a>

[Prototype for a Widget using the Theming Service](https://cloud.indigo.design/share/run/qnyykpry8c4e)

### Parameters for the widget API service:
| parameter   | type   | description |
| --------:   | ----   | ----------- |
| isDarkTheme | bool   | whether the preset theme will be light or dark |
| colors      | Colors | there are seven colors which can be specified in order to build a custom palette for your custom theme - Primary, Secondary, Surface, Error, Success, Warn, Info |
| typeface    | string | the name of the font |
| roundness   | float  | global roundness factor for all of the components, the values it takes are from 0 to 1 |
| elevation   | int    | global elevation factor for all of the components, the values are integer - from 0 to 24 |

[Prototype for an App for the Theming Service](https://cloud.indigo.design/share/run/1rbth3a35r46)

### Acceptance criteria 

## <a name='test-scenarios'>5. Test Scenarios</a>

## <a name='references'>6. References</a>

[Ignite UI for JS Bootstrap Theme Generator](https://www.igniteui.com/bootstrap-theme-generator)
