# 存储操作接口说明

## 上传文件

### 方法签名

```java
public ObjectInfo putObject(String path, String filename, InputStream in)

public ObjectInfo putObject(String path, String filename, File file)
```

### 方法描述

该方法用于将文件上传到指定的存储桶中。

### 参数

| 参数名   | 参数类型      | 描述               |
| -------- | ------------- | ------------------ |
| `path`     | `String`      | 文件路径，表示文件在存储桶中的相对路径 |
| `filename` | `String`      | 文件名，表示要上传的文件的名称         |
| `in`       | `InputStream` | 文件流，表示要上传的文件的内容         |
| `file`       | `File ` | 文件，表示要上传的文件         |

### 返回值

返回一个`ObjectInfo`对象，其中包含了上传成功后的文件URI信息。

### 使用示例

```java
String path = "example/path/";
String filename = "example.jpg";
InputStream in = // Get the input stream of the file to be uploaded

ObjectInfo result = putObject(path, filename, in);
System.out.println("File uploaded successfully. URI: " + result.getUri());
```

## 上传文件夹

### 方法签名

```java
public void putFolder(String path, File folder)
```

### 方法描述

该方法用于将文件夹上传到指定的存放路径。

### 参数

| 参数名   | 参数类型 | 描述                 |
| -------- | -------- | -------------------- |
| `path`   | `String` | 存放路径，表示文件夹在存储桶中的相对路径 |
| `folder` | `File`   | 文件夹对象，表示要上传的文件夹        |
| `isIncludeFolderName` | `boolean`   | 存放路径是否包含文件夹名称（可选）        |

### 使用示例

```java
String path = "example/folder/";
File folder = new File("path/to/folder");

putFolder(path, folder);
System.out.println("Folder uploaded successfully.");
```

## 数据汇聚：拷贝对象到目标存储桶

### 方法签名

```java
public void transferObject(OssTemplate sourceOssTemplate, String sourceBucketName, String sourceDirectoryKey, String destinationDirectoryKey)
```

### 方法描述

该方法用于将源存储桶中的对象拷贝到目标存储桶的指定目录下。

### 参数

| 参数名                     | 参数类型        | 描述                                                         |
| -------------------------- | --------------- | ------------------------------------------------------------ |
| `sourceOssTemplate`        | `OssTemplate`   | 源存储桶的客户端实例                                          |
| `sourceBucketName`         | `String`        | 源存储桶名称                                                 |
| `sourceDirectoryKey`       | `String`        | 源目录，即要拷贝的对象所在的目录路径                           |
| `destinationDirectoryKey`  | `String`        | 目标目录，即拷贝后的对象存放的目录路径                         |

### 使用示例

```java
OssTemplate sourceOssTemplate = // 获取源存储桶的客户端实例
String sourceBucketName = "source-bucket";
String sourceDirectoryKey = "source/directory/";
String destinationDirectoryKey = "destination/directory/";

transferObject(sourceOssTemplate, sourceBucketName, sourceDirectoryKey, destinationDirectoryKey);
System.out.println("Objects transferred successfully.");
```

## 接收文件分片

### 方法签名

```java
public void chunk(Chunk chunk)
```

### 方法描述

该方法用于接收文件的分片，并进行处理。

### 参数

| 参数名              | 参数类型             | 描述                                                         |
| ------------------- | -------------------- | ------------------------------------------------------------ |
| `chunk`             | `Chunk`              | 文件分片对象，包含当前文件块、文件名、存放路径、分块文件内容和唯一 ID |

### 使用示例

```java
Chunk chunk = new Chunk();
chunk.setChunkNumber(1);
chunk.setFilename("example.txt");
chunk.setPath("path/to/save");
chunk.setFile(file); // 设置分块文件内容，其中 `file` 是 `MultipartFile` 对象
chunk.setGuid("unique-id");

chunk(chunk);
System.out.println("Chunk received and processed successfully.");
```

## 合并分片

### 方法签名

```java
public ObjectInfo merge(String guid)
```

### 方法描述

该方法用于将指定唯一 ID 的文件分片进行合并，并返回合并后的文件信息。

### 参数

| 参数名   | 参数类型 | 描述               |
| -------- | -------- | ------------------ |
| `guid`   | `String` | 文件的唯一 ID      |

### 返回值

合并后的文件信息，类型为 `ObjectInfo`。

### 使用示例

```java
String guid = "unique-id";

ObjectInfo objectInfo = merge(guid);
System.out.println("File merged successfully.");
```

