In this article, you will learn how to set up an emoji picker

## Selected emoji category tint color

Color for the selected emoji category. The default value of this property is `.systemBlue`.

```swift
viewController.selectedEmojiCategoryTintColor = .systemRed
```

## Arrow direction

The direction of the arrow for EmojiPicker. The default value of this property is `.up`.

```swift
viewController.arrowDirection = .up
```

## Horizontal inset

Inset from the `sourceView` border. The default value of this property is `0`.

```swift
viewController.horizontalInset = 0
```

## Is dismissed after choosing

Defines whether to dismiss emoji picker or not after choosing. The default value of this property is `true`.

```swift
viewController.isDismissedAfterChoosing = true
```

## Custom height

Custom height for EmojiPicker. The default value of this property is `nil`.

```swift
viewController.customHeight = 300
```

## Feedback generator style

Feedback generator style. To turn off, set `nil` to this parameter. The default value of this property is `.light`.

```swift
viewController.feedbackGeneratorStyle = .soft
```