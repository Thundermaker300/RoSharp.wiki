The Price Floor APIs within the Marketplace API allows accessing data about Roblox price floors.

## Get Price Floors
```cs
using RoSharp.API;
using RoSharp.Enums;
using System.Collections.ObjectModel;

ReadOnlyDictionary<AssetType, int> priceFloors = await MarketplaceAPI.GetPriceFloorsAsync(<session>);
foreach (KeyValuePair<AssetType, int> floor in priceFloors)
{
    Console.WriteLine($"{floor.Key} : {floor.Value}");
}
```
This code sample will retrieve and log the price floor for all asset types that have a price floor.

The session is required as price floor data is unavailable without an authenticated user. However, the session parameter _can_ be set to `null` if a [Global Session](https://github.com/Thundermaker300/RoSharp/wiki/Global-Sessions) is being used.

## Get Price Floor for AssetType
```cs
using RoSharp;
using RoSharp.API;
using RoSharp.Enums;

int? cost = await MarketplaceAPI.GetPriceFloorForAssetTypeAsync(<assetType>, <session>);
Console.WriteLine(cost);
```
This code sample will retrieve and log the price floor for the given asset type. Note that the return value is a nullable int since some asset types (eg. Animations) do not have a price floor.

The session is required as price floor data is unavailable without an authenticated user. However, the session parameter _can_ be set to `null` if a [Global Session](https://github.com/Thundermaker300/RoSharp/wiki/Global-Sessions) is being used.