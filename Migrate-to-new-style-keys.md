With version `1.2.3` we changed the naming format for our style keys to a more readable syntax.

`Style.[Core/Syncfusion].[Control].[StyleName]`

For instance, some style keys.

`Style.Core.Label.Icon.MaterialDesign`
This is a `Core` style for the `Label` control. It uses an `IconFont` from `MaterialDesigns`.

```xaml
<Style x:Key="Style.Core.Label.Icon.MaterialDesign" TargetType="Label" BasedOn="{StaticResource Style.Core.Label.Icon}">
    <Setter Property="FontFamily" Value="{StaticResource MaterialDesignIcons}" />
    <Setter Property="FontSize" Value="Large"/>
    <Setter Property="TextColor" Value="{AppThemeBinding Light={StaticResource White}, Dark={StaticResource Black}}"/>
    <Setter Property="LineHeight" Value="{OnPlatform Default=1.25, iOS=-1}"/>
</Style>
```

## Migration
### Styles
If you want to migrate, search and replace the old keys with the new keys.

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.Label.Default                               | LabelStyle                                             |
| Style.Core.Label.Icon                                  | IconLabelStyle                                         |
| Style.Core.Label.Icon.MaterialDesign                   | MaterialFontFamilyIconLabelStyle                       |
| Style.Core.Label.GroupingHeader                        | GroupingHeaderLabelStyle                               |
| Style.Core.Label.Small                                 | SmallLabelStyle                                        |
| Style.Core.Label.VerySmall                             | VerySmallLabelStyle                                    |
| Style.Core.Label.Medium                                | MediumLabelStyle                                       |
| Style.Core.Label.Primary                               | PrimaryLabelStyle                                      |
| Style.Core.Label.Link                                  | LinkLabelStyle                                         |
| Style.Core.Label.IconSettings.MaterialDesign           | MaterialSettingsIconLabelStyle                         |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.StackLayout.Header                          | StackLayoutHeaderStyle                                 |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.Border.Profile                              | ProfileBorderStyle                                     |
| Style.Core.BoxView.Separator                           | SeparatorStyle                                         |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.Shell.Default                               | DefaultShellStyle                                      |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.ContentPage.Default                         | DefaultPageStyle                                       |


### ItemTemplates
| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| DataTemplate.Syncfusion.Swipe.Delete                   | DeleteGestureSwipeTemplate                             |
| DataTemplate.Syncfusion.Swipe.EditDelete               | EditDeleteGestureSwipeTemplate                         |
| DataTemplate.Syncfusion.Swipe.Print3d                  | PrintGestureSwipeTemplate                              |
| DataTemplate.Syncfusion.Swipe.Print3dView              | PrintViewGestureSwipeTemplate                          |
| DataTemplate.Syncfusion.Swipe.ViewDelete               | ViewDeleteGestureSwipeTemplate                         |
| DataTemplate.Syncfusion.Swipe.ExecuteEdit              | ExecuteEditGestureSwipeTemplate                        |
| DataTemplate.Syncfusion.Swipe.Edit                     | EditGestureSwipeTemplate                               |
| DataTemplate.Syncfusion.Swipe.View                     | ViewGestureSwipeTemplate                               |
| DataTemplate.Syncfusion.Swipe.Execute                  | ExecuteGestureSwipeTemplate                            |
| DataTemplate.Syncfusion.Swipe.EditExport               | EditExportGestureSwipeTemplate                         |
| DataTemplate.Syncfusion.Swipe.DeleteEditView           | DeleteEditViewGestureSwipeTemplate                     |
| DataTemplate.Syncfusion.Swipe.ViewEdit                 | ViewEditGestureSwipeTemplate                           |
| DataTemplate.Syncfusion.Swipe.ViewEditDelete           | ViewEditDeleteGestureSwipeTemplate                     |
| DataTemplate.Syncfusion.Swipe.DuplicateEditDelete      | DuplicateEditDeleteGestureSwipeTemplate                |
| DataTemplate.Core.ThemeColorInfo.Enhanced              | DefaultThemeColorInfoItemTemplate                      |
| DataTemplate.Core.TutorialStep.Default                 | TutorialStepItemTemplate                               |
| DataTemplate.Core.ProVersionFeature.Default            | ProFeatureItemTemplate                                 |
| DataTemplate.Syncfusion.ProVersionFeature.Default      | ProFeatureItemTemplate                                 |
| DataTemplate.Core.AppEvent.Default                     | AppEventTemplate                                       |
| DataTemplate.Core.LocalizationInfo.Default             | LanguageItemTemplate                                   |
| DataTemplate.Core.LocalizationInfo.Selected            | LanguageSelectedItemTemplate                           |
| DataTemplate.Core.ChangelogInfo.Default                | ChangelogItemTemplate                                  |
| DataTemplate.Core.ChangeInfo.Default                   | ChangeInfoItemTemplate                                 |
| DataTemplate.Core.ThemeColorInfo.Default               | DefaultThemeColorInfoListViewItemTemplate              |
| DataTemplate.Core.ColorInfo.Default                    | ColorInfoListViewItemTemplate                          |
| DataTemplate.Core.Header.Group                         | GroupHeaderTemplate                                    |
| DataTemplate.Syncfusion.Header.Group                   | GroupHeaderSyncfusionTemplate                          |
| DataTemplate.Core.Flyout.Default                       | DefaultFlyoutTemplate                                  |

List will be continued...