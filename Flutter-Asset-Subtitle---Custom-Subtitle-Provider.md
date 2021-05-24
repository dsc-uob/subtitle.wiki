# AssetSubtitle
In flutter asset case you have to create your custom provider class (called it like `AssetSubtitle`) by extends `SubtitleProvider`, and use `rootBundle` to load the string of asset file, after created it, do like first example, just replace providers to be instance of your new class, like:

```dart
class AssetSubtitle extends SubtitleProvider {
  /// The subtitle path in your assets.
  final String path;
  /// Current subtitle type, if you let null, it will detected auto.
  final SubtitleType? type;

  const AssetSubtitle(
    this.path, {
    this.type,
  });

  @override
  Future<SubtitleObject> getSubtitle() async {
    // Preparing subtitle file data by reading the file.
    final data = await rootBundle.loadString(path);

    // Find the current format type of subtitle.
    final ext = extension(path);
    final type = this.type ?? getSubtitleType(ext);

    return SubtitleObject(data: data, type: type);
  }
}
```

After create your own class, you can use it with two ways to dealing with subtitles files, firstly using `SubtitleController` and it's the easly way, secondly by using `SubtitleProvider` and `SubtitleParser`, this are both of ways:

- ### By `SubtitleController`:
Firstly provide the path of subtitle in your flutter assets project, after that you can use you new class `AssetSubtitle(path)`:

```dart
var path = 'files/subtitles.vtt';
var controller = SubtitleController(
  provider: AssetSubtitle(url),
);
```

- ### By `SubtitleProvider` and `SubtitleParser`:
Like the last one, provide the path of subtitle in your flutter assets, and subtitle provider, after that create a new object of `SubtitleObject` and `await` it to preparing the subtitle data, in the last you can use `SubtitleParser` to parsing the subtitles:

```dart
var path = 'files/subtitles.vtt';
SubtitleProvider provider = AssetSubtitle(path);
SubtitleObject object = await provider.getSubtitle();
SubtitleParser parser = SubtitleParser(object);     
```

After creating the controller you have to initialize it by call `controller.initial()`, it's `async` function, so you have to `await` it.

```dart
await controller.initial();
```

### What is next?

When you intialize it, you can use this methods to dealing with subtitles using [SubtitleController](https://pub.dev/documentation/subtitle/latest/subtitle/SubtitleController-class.html), see the [SubtitleController Documentation](https://github.com/dsc-uob/subtitle/wiki/Home/Subtitle-Controller) for more. Check the [API Reference](https://pub.dev/documentation/subtitle/latest/) for more.