## Server Side UI Customization
Since every client had to provide a *Theme* implementation in order to customize the client call and chat UIs, has now been integrated a new convenient and centralized way to achieve the same result.
### [Logo Customization](https://developers.kaleyra.io/reference/video-v2-companythemelogo-put)
### [Theme Customization](https://developers.kaleyra.io/reference/video-v2-companytheme-put)

## Client Side UI Customization

A KaleyraVideo theme object can be updated at any time specifying following parameters:

- font family
- default style // (Day/Night/System)
- day colors and logo configuration
- night colors and logo configuration

Be aware that if the theme is not customized, the call will display as watermark the logo that has been provided to the company rest registration.

```kotlin
val themeColorSeed = Color(0xFF0087E2).toArgb()
KaleyraVideo.theme =
  CompanyUI.Theme(
    fontFamily = androidx.compose.ui.text.font.FontFamily.SansSerif,
    defaultStyle = CompanyUI.Theme.DefaultStyle.System,
    day = CompanyUI.Theme.Style(
      logo = Uri.parse("https.//example.com/your-logo.png"),
      colors = CompanyUI.Theme.Colors.Seed(color = themeColorSeed)
    ),
    night = CompanyUI.Theme.Style(
      logo = Uri.parse("https.//example.com/your-logo.png"),
      colors = CompanyUI.Theme.Colors.Seed(color = themeColorSeed)
    )
)
```