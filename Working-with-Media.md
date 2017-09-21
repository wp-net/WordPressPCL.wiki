Here is a list of methods and examples of working with Media

## GetAll()

```C#
// returns all media
var media = await client.Media.GetAll();
```

## GetByID

```C#
// returns media by ID
var media = await client.Media.GetByID(123);
```

## Query
Create parametrized request
```C#
// returns result of query
var queryBuilder = new MediaQueryBuilder();
queryBuilder.PerPage = 40;
queryBuilder.Page = 2;
queryBuilder.Before = DateTime.Now;
var media = await client.Pages.Query(queryBuilder);
```

## Create new Media

```C#
// returns created media
// for create media item you must read them to Stream. Media items can be audio, video, image, pdf ot any othe type supported by wordpress
Stream s = File.OpenRead("pathToMedia/media.jpg");
if (await client.IsValidJWToken())
{
    var createdMedia = await client.Media.Create(s,"media.jpg");
}
```

## Update Media

```C#
// returns updated media
var media= client.Media.GetByID(123);
page.Content.Raw = "New Content";
if (await client.IsValidJWToken())
{
    var updatedPage = await client.Media.Update(page);
}
```

## Delete Media

```C#
// returns result of deletion
if (await client.IsValidJWToken())
{
    var result = await client.Media.Delete(123);
}
```