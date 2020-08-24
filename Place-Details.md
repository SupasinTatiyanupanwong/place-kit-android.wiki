The Place Kit provides your app with rich information about places, including the place's name and address, the geographical location specified as latitude/longitude coordinates, the type of place (such as night club, pet store, museum), and more. To access this information for a specific place, you can use the place ID, a stable identifier that uniquely identifies a place.

## Place details

The `Place` object provides information about a specific place. You can get hold of a `Place` object in the following ways:

* Call `PlacesClient.fetchPlace()` – See the guide to [getting a place by ID](https://github.com/SupasinTatiyanupanwong/place-kit-android/wiki/Place-Details#get-a-place-by-id).

## Get a place by ID

A place ID is a textual identifier that uniquely identifies a place. In the Place Kit, you can retrieve the ID of a place by calling `Place.getId()`. The [Place Autocomplete](https://github.com/SupasinTatiyanupanwong/place-kit-android/wiki/Place-Autocomplete) service also returns a place ID for each place that matches the supplied search query and filter. You can store the place ID and use it to retrieve the `Place` object again later.

To get a place by ID, call `PlacesClient.fetchPlace()`, passing a `FetchPlaceRequest`.

The API returns a `FetchPlaceResponse` in a `Task`. The `FetchPlaceResponse` contains a `Place` object matching the supplied place ID.

The following code example shows calling `fetchPlace()` to get details for the specified place.

```java
// Define a Place ID.
final String placeId = "INSERT_PLACE_ID_HERE";

// Specify the fields to return.
final List<Place.Field> placeFields = Arrays.asList(Place.Field.ID, Place.Field.NAME);

// Construct a request object, passing the place ID and fields array.
final FetchPlaceRequest request = new FetchPlaceRequest.Builder()
        .setPlaceId(placeId)
        .setPlaceFields(placeFields)
        .build();

mPlacesClient.fetchPlace(request)
        .addOnSuccessListener(new OnSuccessListener<FetchPlaceResponse>() {
            @Override
            public void onSuccess(@Nullable FetchPlaceResponse response) {
                Place place = response.getPlace();
                Log.i(TAG, "Place found: " + place.getName());
            }
        })
        .addOnFailureListener(new OnFailureListener() {
            @Override
            public void onFailure(@NonNull Exception exception) {
                Log.e(TAG, Log.getStackTraceString(exception));
            }
        });
```

## Usage limits

Please consults with the API provider's documentation on usage limits.

## Display attributions in your app

Please consults with the API provider's documentation on attributions.

## Troubleshooting

Please consults with the API provider's documentation on troubleshooting.
