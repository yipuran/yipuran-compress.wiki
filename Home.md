## インタフェース TarGzipProcessor
（規則）

|ファイル|拡張子|
|:--:|:--|
|tarファイル|tar|
|gzipファイル|gz|
|tar and gzip ファイル|tar.gz|

### path配下を tar+gzip 圧縮してファイル作成する 
```java
List<FileCollection> fileCollections =
Arrays.stream(new File(path).listFiles()).map(e->FileCollection.of(e.getAbsolutePath())).collect(Collectors.toList());
TarGzipProcessor processor = ()->fileCollections;
Collection<String> entries = processor.compress(targzipPath);
```
### path配下１つのディレクトリツリーで tar+gzip 圧縮してファイル作成する 
```java
FileCollection fileCollection = FileCollection.of(path);
TarGzipProcessor processor = ()->Arrays.asList(fileCollection);
Collection<String> entries = processor.compress(targzipPath);
```
