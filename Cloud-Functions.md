# Cloud Functions Tutorial

First ensure you have **firebase-tools** installed and: `npm install -g firebase-tools`

Next move to the cloud functions directory and install package dependencies. Also ensure you are logged into firebase CLI:

From within the zip directory:

1) `cd functions/ && npm install`

2) `firebase login`

If you have more than one firebase project it may ask you to select a project: choose zip

## Writing Cloud Functions

All cloud functions live in the index.ts file, and must be exported in order to be deployed. An example function would could be:

    export const repeat = functions.https.onCall((data, context) => {
      return {
        repeat_message: data.message,
        repeat_count: data.count + 1,
      }
    });

Where the data variable is a json object passed from the app when calling the cloud function. An example of calling the function is in a later section.

In order to prevent cluttering the main file, you can create a seperate TS file to group functions all dealing with the same page or feature, import them into the main index.ts file and export them there.

## Deploying

Once you have written your cloud function and are ready to deploy it for testing run:

`firebase deploy --only functions`

## Calling your function
Import the cloud functions package:

    import 'package:cloud_functions/cloud_functions.dart';

Getting an instance of the callable function:

    final HttpsCallable callable = CloudFunctions.instance.getHttpsCallable(
      functionName: 'YOUR_CALLABLE_FUNCTION_NAME',
    );

### Calling the function (no parameters):

    HttpsCallableResult resp = await callable.call();

### Calling the function with parameters:

    HttpsCallableResult resp = await callable.call(<String, dynamic>{
      'YOUR_PARAMETER_NAME': 'YOUR_PARAMETER_VALUE',
    });

### Access return values (if given):

    resp.data['key']