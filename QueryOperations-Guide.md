# 查询操作接口说明

## 获取全部 Bucket

### 方法签名

```java
public List<Bucket> getAllBuckets()
```

### 方法描述

该方法用于获取全部的 Bucket 列表。

### 返回值

返回类型为 `List<Bucket>`，表示全部的 Bucket 列表。

### `Bucket` 对象描述

### 使用示例

```java
List<Bucket> buckets = getAllBuckets();
System.out.println("All Buckets:");

for (Bucket bucket : buckets) {
    System.out.println(bucket.getName());
}
```

## 根据文件前缀查询文件

### 方法签名

```java
public List<ObjectInfo> listObjects(String path)
```

### 方法描述

该方法用于根据文件前缀查询文件，返回满足条件的 Object 信息列表。

### 参数

| 参数名   | 参数类型 | 描述               |
| -------- | -------- | ------------------ |
| `path`   | `String` | 文件目录           |

### 返回值

返回满足条件的文件 Object 信息列表，类型为 `List<ObjectInfo>`。

### 使用示例

```java
String path = "path/to/files";

List<ObjectInfo> objectInfos = listObjects(path);
System.out.println("Files in path: " + path);

for (ObjectInfo objectInfo : objectInfos) {
    System.out.println("Name: " + objectInfo.getName());
}
```

## 获取文件信息

### 方法签名

```java
public ObjectInfo getObjectInfo(String objectName)
```

### 方法描述

该方法用于获取指定文件的详细信息。

### 参数

| 参数名       | 参数类型 | 描述     |
| ------------ | -------- | -------- |
| `objectName` | `String` | 文件全路径 |

### 返回值

返回指定文件的详细信息，类型为 `ObjectInfo`。

### 使用示例

```java
String objectName = "path/to/file";

ObjectInfo objectInfo = getObjectInfo(objectName);
System.out.println("File Information:");
System.out.println("Name: " + objectInfo.getName());
System.out.println("URI: " + objectInfo.getUri());
System.out.println("URL: " + objectInfo.getUrl());
System.out.println("Upload Time: " + objectInfo.getUploadTime());
```

## 下载文件

### 方法签名

```java
public File getFile(String objectName, String localFilePath)
```

### 方法描述

该方法用于将指定的文件下载到本地存储位置。

### 参数

| 参数名          | 参数类型 | 描述           |
| --------------- | -------- | -------------- |
| `objectName`    | `String` | 文件全路径     |
| `localFilePath` | `String` | 存放位置       |

### 返回值

返回类型为 `File`，表示下载的文件。

### 使用示例

```java
String objectName = "path/to/file";
String localFilePath = "local/path/to/save/file";

File file = getFile(objectName, localFilePath);
System.out.println("File downloaded successfully. File path: " + file.getAbsolutePath());
```

## 获取目录结构

### 方法签名

```java
public ObjectTreeNode getTreeList(String path)
```

### 方法描述

该方法用于获取指定目录的目录结构，并以树形结构返回。

### 参数

| 参数名 | 参数类型 | 描述   |
| ------ | -------- | ------ |
| `path` | `String` | 目录   |

### 返回值

返回指定目录的目录结构，类型为 `ObjectTreeNode`。

### 使用示例

```java
String path = "path/to/directory";

ObjectTreeNode treeList = getTreeList(path);
```

