## Image resolution

I mostly tested the application with 2340x1080 and 1000x462 screenshots but it should for any normal modern device resolution.

## Performance

Performance should be fine on desktop but is currently lacking on mobile devices. It currently takes about 12s on a high end Android to process 4 screenshots which is the amount it was initially intended to be used with.

#### Update v1.2.0 
With multi-threading support the duration to process 4 screenshots on Android has dropped down to about 4s (tested on a ROG Phone 2).

## Size

The OpenCVJS module makes up for most of the application size at about 7MB. It is a PWA so I recommend installing it to avoid download time and data consumption.

