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
| Style.Core.Label.Headline                              | HeadlineLabelStyle                                     |
| Style.Core.Label.HeadlinePrimary                       | PrimaryHeadlineLabelStyle                              |
| Style.Core.Label.HeadlinePrimary                       | PrimaryHeaderLabelStyle                                |
| Style.Core.Label.TitleView                             | TitleViewHeadlineLabelStyle                            |
| Style.Core.Label.Settings                              | SettingsLabelStyle                                     |
| Style.Core.Label.Warning                               | WarningLabelStyle                                      |
| Style.Core.Label.Link                                  | LinkLabelStyle                                         |
| Style.Core.Label.IconSettings.MaterialDesign           | MaterialSettingsIconLabelStyle                         |
| Style.Core.Label.Icon.MaterialDesign                   | MaterialFontFamilyIconLabelStyle                       |
| Style.Core.Label.Icon.MaterialDesign.TextInputLayout   | TextInputLayoutMaterialIconLabelStyle                  |
| Style.Core.Label.IconPrimary.MaterialDesign            | PrimaryMaterialFontFamilyIconLabelStyle                |
| Style.Core.Label.IconSmall.MaterialDesign              | MaterialFontFamilyIconSmallLabelStyle                  |
| Style.Core.Label.Error                                 | ErrorLabelStyle                                        |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.Span.Icon.MaterialDesign                    | MaterialFontIconSpanStyle                              |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.CheckBox.Default                            | DefaultCheckBoxStyle                                   |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.MultiSelectComboBox.Default           | DefaultComboBoxStyle                                   |
| Style.Syncfusion.SfComboBox.Default                    | DefaultComboBoxStyle                                   |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.ActivityIndicator.Default                   | DefaultActivityIndicator                               |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.Button.Icon                                 | IconButtonStyle                                        |
| Style.Core.Button.Default                              | DefaultButtonStyle                                     |
| Style.Core.Button.RoundedLong                          | RoundedLongButtonStyle                                 |
| Style.Core.Button.Link                                 | LinkButtonStyle                                        |
| Style.Core.Button.LinkRound                            | LinkRoundButtonStyle                                   |
| Style.Core.Button.LoginGoogle                          | GoogleLoginButtonStyle                                 |
| Style.Core.Button.Icon.MaterialDesign                  | MaterialDesignIconButtonStyle                          |
| Style.Core.Button.IconRound.MaterialDesign             | RoundMaterialDesignIconButtonStyle                     |
| Style.Core.Button.IconPrimary.MaterialDesign           | PrimaryMaterialDesignIconButtonStyle                   |
| Style.Core.Button.IconRound.EmergencyStop              | RoundEmergencyStopIconButtonStyle                      |
| Style.Core.Button.IconRound                            | RoundIconButtonStyle                                   |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.BorderlessEntry.Default                     | DefaultBorderlessEntry                                 |
| Style.Core.BorderlessEntry.Password                    | PasswordBorderlessEntryStyle                           |
| Style.Core.Entry.Default                               | DefaultEntryStyle                                      |
| Style.Core.Entry.Password                              | PasswordEntryStyle                                     |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.StackLayout.Header                          | StackLayoutHeaderStyle                                 |
| Style.Core.StackLayout.Modal                           | ModalInputPageStackLayoutStyle                         |
| Style.Core.VerticalStackLayout.Modal                   | VerticalModalInputPageStackLayoutStyle                 |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.Grid.Default                                | DefaultGridStyle                                       |
| Style.Core.Grid.Settings                               | DefaultSettingsGridStyle                               |
| Style.Core.Grid.ShellTitleView                         | ShellTitleViewGridStyle                                |
| Style.Core.Grid.Warning                                | WarningGridStyle                                       |
| Style.Core.TapAnimationGrid.Default                    | DefaultTapAnimationGridStyle                           |
| Style.Core.Grid.Panel                                  | PanelGridStyle                                         |
| Style.Core.Grid.Panel.Modal                            | ModalPanelGridStyle                                    |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.Border.Profile                              | ProfileBorderStyle                                     |
| Style.Core.Border.CardView                             | CardViewBorderStyle                                    |
| Style.Core.Border.PanelCardView                        | PanelCardViewBorderStyle                               |
| Style.Core.Border.MinimalPanelCardView                 | MinimalPanelCardViewBorderStyle                        |
| Style.Core.Border.BrightMinimalPanelCardView           | BrightMinimalPanelCardViewBorderStyle                  |
| Style.Core.BoxView.Separator                           | SeparatorStyle                                         |
| Style.Core.Border.Circle                               | CircleBorderStyle                                      |
| Style.Core.Border.MenuSeparator                        | MenuSeparatorBorderStyle                               |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.Shell.Default                               | DefaultShellStyle                                      |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Core.ContentPage.Default                         | DefaultPageStyle                                       |
| Style.Core.ContentPage.Modal                           | ModalPageStyle                                         |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfTabView.Default                     | DefaultSfTabViewStyle                                  |
| Style.Syncfusion.SfTabView.Default                     | TabViewDefaultStyle                                    |
| Style.Syncfusion.SfTabItem.Default                     | DefaultSfTabViewItemStyle                              |
| Style.Syncfusion.SfTabItem.Icon.MaterialDesign         | MaterialIconSfTabViewItemStyle                         |
| Style.Syncfusion.SfTabItem.Icon.MaterialDesign         | MaterialIconTabViewItemStyle                           |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfAccordion.Default                   | DefaultSfAccordionStyle                                |
| Style.Syncfusion.AccordionItem.Default                 | DefaultSfAccordionItemStyle                            |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfBadgeView.Default                   | DefaultBadgeViewStyle                                  |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfChipGroup.Default                   | DefaultSfChipGroupStyle                                |
| Style.Syncfusion.SfChip.Default                        | DefaultSfChipStyle                                     |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfNumericEntry.Default                | NumericEntryStyle                                      |
| Style.Syncfusion.SfNumericEntry.Transparent            | TransparentNumericTextboxStyle                         |
| Style.Syncfusion.SfNumericEntry.Currency               | CurrencySfNumericEntryStyle                            |
| Style.Syncfusion.SfNumericEntry.Percent                | PercentageSfNumericEntryStyle                          |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SearchableListView.Default            | DefaultSfListViewStyle                                 |
| Style.Syncfusion.SearchableListView.DeleteEdit         | ListViewDeleteEditGestureSwipeableStyle                |
| Style.Syncfusion.SearchableListView.PrintDeleteView    | ListViewPrintDeleteViewGestureSwipeableStyle           |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfBusyIndicator.Loading               | LoadingBusyIndicatorStyle                              |
| Style.Syncfusion.SfBusyIndicator.Connecting            | ConnectingBusyIndicatorStyle                           |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfTextInputLayout.Default             | DefaultSfTextInputLayoutStyle                          |
| Style.Syncfusion.SfTextInputLayout.Default             | DefaultTextInputLayoutStyle                            |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfCartesianChart.Default              | NumericOnlySfCartesianChartStyle                       |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfDateTimePicker.Default             | DefaultSfDateTimePickerStyle                            |

| New key                                                | Old Key                                                | 
| -------------------------------------------------------|:------------------------------------------------------:|
| Style.Syncfusion.SfSlider.Default                      | DefaultSliderStyle                                     |
| Style.Syncfusion.SfSlider.Primray                      | PrimraySliderStyle                                     |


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
| DataTemplate.Syncfusion.Header.Default                 | DefaultHeaderTemplate                                  |

List will be continued...