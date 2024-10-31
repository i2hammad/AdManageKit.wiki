# AdViewModel Usage Documentation

## Overview
`AdViewModel` is an application-level `ViewModel` designed to manage and preload native ads for Android applications. It allows multiple activities to share ad data, ensuring that ads loaded in one activity can be reused in another, reducing redundant network requests and improving user experience.

This document explains how to use the `AdViewModel` to manage ads effectively across your Android app.

## Features
- **Application-Level ViewModel**: Use the `AdViewModel` across multiple activities to share loaded ads.
- **Ad Preloading**: Preload ads in one activity and reuse them in others, avoiding delays when displaying ads.
- **Dynamic Retry Mechanism**: Set custom retry limits for loading ads to handle loading issues more effectively.

## Setup and Usage

### Step 1: Add Dependencies
Ensure you have the required dependencies in your `build.gradle` file for AdMob and ViewModel:

```gradle
dependencies {
    implementation 'com.google.android.gms:play-services-ads:20.3.0'
    implementation 'androidx.lifecycle:lifecycle-viewmodel:2.3.1'
}
```

### Step 2: Create the AdViewModel
The `AdViewModel` class is responsible for managing the ad loading and sharing it across activities. Below is the implementation:

```kotlin
import android.app.Application
import android.util.Log
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.LiveData
import androidx.lifecycle.MutableLiveData
import com.google.android.gms.ads.AdLoader
import com.google.android.gms.ads.AdRequest
import com.google.android.gms.ads.LoadAdError
import com.google.android.gms.ads.nativead.NativeAd
import com.google.android.gms.ads.AdListener

class AdViewModel(application: Application) : AndroidViewModel(application) {

    private val adLiveDataMap: MutableMap<String, MutableLiveData<NativeAd?>> = mutableMapOf()
    private val retryCountMap: MutableMap<String, Int> = mutableMapOf()
    private var maxRetriesMap: MutableMap<String, Int> = mutableMapOf()

    fun getAdLiveData(adUnitId: String): LiveData<NativeAd?> {
        if (!adLiveDataMap.containsKey(adUnitId)) {
            adLiveDataMap[adUnitId] = MutableLiveData(null)
            retryCountMap[adUnitId] = 0
            maxRetriesMap[adUnitId] = 3 // Default number of retries
        }
        return adLiveDataMap[adUnitId]!!
    }

    fun setMaxRetries(adUnitId: String, maxRetries: Int) {
        maxRetriesMap[adUnitId] = maxRetries
    }

    fun preloadAd(context: Context, adUnitId: String) {
        val adLoader = AdLoader.Builder(context, adUnitId).forNativeAd { loadedNativeAd ->
            adLiveDataMap[adUnitId]?.value = loadedNativeAd
            retryCountMap[adUnitId] = 0
        }.withAdListener(object : AdListener() {
            override fun onAdFailedToLoad(adError: LoadAdError) {
                adLiveDataMap[adUnitId]?.value = null
                val retryCount = retryCountMap[adUnitId] ?: 0
                val maxRetries = maxRetriesMap[adUnitId] ?: 3

                if (retryCount < maxRetries) {
                    retryCountMap[adUnitId] = retryCount + 1
                    Log.d("AdViewModel", "Retrying ad load for $adUnitId, attempt: ${retryCount + 1}")
                    preloadAd(context, adUnitId)
                } else {
                    Log.d("AdViewModel", "Max retries reached for ad unit $adUnitId, ad failed to load.")
                }
            }
        }).build()

        adLoader.loadAd(AdRequest.Builder().build())
    }
}
```

### Step 3: Preload Ads in Splash Activity
Preload ads in the `SplashActivity` to make them available for subsequent activities.

```kotlin
class SplashActivity : AppCompatActivity() {
    private lateinit var adViewModel: AdViewModel

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_splash)

        // Get the shared ViewModel
        adViewModel = ViewModelProvider(this.applicationContext as Application).get(AdViewModel::class.java)

        // Preload multiple ads with specific retry limits
        adViewModel.setMaxRetries("ad_unit_id_1", 5)
        adViewModel.setMaxRetries("ad_unit_id_2", 2)

        adViewModel.preloadAd(this, "ad_unit_id_1")
        adViewModel.preloadAd(this, "ad_unit_id_2")

        // Navigate to MainActivity after loading
        startActivity(Intent(this, MainActivity::class.java))
    }
}
```

### Step 4: Use Ads in Main Activity
In `MainActivity`, observe the `LiveData` from `AdViewModel` and display the ad when available.

```kotlin
class MainActivity : AppCompatActivity() {
    private lateinit var adViewModel: AdViewModel

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Get the shared ViewModel
        adViewModel = ViewModelProvider(this.applicationContext as Application).get(AdViewModel::class.java)

        val adView1 = findViewById<NativeBannerMedium>(R.id.nativeBannerMedium1)
        val adView2 = findViewById<NativeBannerMedium>(R.id.nativeBannerMedium2)

        // Observe the first ad unit
        adViewModel.getAdLiveData("ad_unit_id_1").observe(this, { nativeAd ->
            if (nativeAd != null) {
                adView1.visibility = View.VISIBLE
                adView1.displayAd(nativeAd)
            } else {
                Log.d("MainActivity", "Ad for ad_unit_id_1 is not available yet.")
            }
        })

        // Observe the second ad unit
        adViewModel.getAdLiveData("ad_unit_id_2").observe(this, { nativeAd ->
            if (nativeAd != null) {
                adView2.visibility = View.VISIBLE
                adView2.displayAd(nativeAd)
            } else {
                Log.d("MainActivity", "Ad for ad_unit_id_2 is not available yet.")
            }
        })
    }
}
```

## Best Practices
1. **Retry Limit**: Adjust the retry limit based on the importance of the ad. High-priority ads may have a higher retry count.
2. **Lifecycle Management**: Since `AdViewModel` is application-scoped, make sure to properly manage the lifecycle of ads to avoid memory leaks.
3. **Check for Null Values**: Always check if the `LiveData` value is `null` before attempting to display the ad, as network issues may prevent ad loading.

## Notes
- **Application Context**: The `AdViewModel` is scoped to the application, allowing data to be shared across activities seamlessly.
- **AdMob Configuration**: Ensure that your AdMob account and ad unit IDs are correctly set up in the Google AdMob console.

## Troubleshooting
- **Ad Not Loading**: Ensure internet connectivity, and verify that the ad unit ID is correctly set up in your AdMob console.
- **Retry Not Working**: Check the `maxRetries` value and logs to verify if the retry mechanism is being triggered as expected.

## License
This project is licensed under the MIT License. See the LICENSE file for more details.

