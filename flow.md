# Ad Loading Flow Guide

Hướng dẫn chi tiết về luồng load và hiển thị quảng cáo trong ứng dụng, từ khởi tạo đến hiển thị tại các màn hình cụ thể.

## Tổng quan luồng

Luồng load ads được thực hiện theo các bước tuần tự sau:

1. **UMP Consent** (Chỉ áp dụng cho Tier 1 countries)
2. **Load Remote Config**
3. **Load Interstitial Splash & Banner Splash** (đồng thời)
4. **Preload Native Ads cho màn Language** (sau khi Splash ads load thành công)
5. **Hiển thị Native Ads tại màn Language**
6. **Preload Native Ads cho màn Onboarding** (khi user chọn ngôn ngữ)
7. **Hiển thị Native Ads tại màn Onboarding**

---

## 1. UMP Consent (User Messaging Platform)

### Mục đích
Đối với các quốc gia Tier 1, cần yêu cầu sự đồng ý của người dùng (GDPR/CCPA) trước khi load bất kỳ quảng cáo nào.

### Implementation

```kotlin
// Kiểm tra nếu là Tier 1 country
if (isTier1Country()) {
    consentManager.initReleaseConsent(
        onConsentResponse = object : OnConsentResponse {
            override fun onResponse(errorMessage: String?) {
                // Nếu có lỗi, vẫn tiếp tục flow
                if (errorMessage != null) {
                    Log.e(TAG, "UMP Consent Error: $errorMessage")
                }
                // Sau khi có consent, bắt đầu load Remote Config
                getRemoteConfig {
                    checkRemoteConfigResult()
                }
            }

            override fun onPolicyRequired(isRequired: Boolean) {
                // Xử lý nếu cần hiển thị policy
                Log.d(TAG, "Policy required: $isRequired")
            }
        }
    )
} else {
    // Không phải Tier 1, bỏ qua UMP và load Remote Config trực tiếp
    getRemoteConfig {
        checkRemoteConfigResult()
    }
}
```

### Lưu ý
- Chỉ gọi UMP consent cho Tier 1 countries
- Phải đợi `onResponse` callback trước khi tiếp tục flow
- Nếu có lỗi, vẫn tiếp tục flow để không block app

---

## 2. Load Remote Config

### Mục đích
Lấy cấu hình từ server để xác định các ads nào được bật/tắt, ad unit IDs, và các tham số khác.

### Implementation

```kotlin
private fun getRemoteConfig(onComplete: () -> Unit) {
    // Load remote config từ Firebase Remote Config hoặc server của bạn
    remoteConfig.fetchAndActivate()
        .addOnCompleteListener { task ->
            if (task.isSuccessful) {
                Log.d(TAG, "Remote Config loaded successfully")
            } else {
                Log.e(TAG, "Remote Config failed: ${task.exception}")
            }
            // Luôn gọi onComplete để tiếp tục flow
            onComplete()
        }
}

private fun checkRemoteConfigResult() {
    // Kiểm tra và lưu các config cần thiết
    val canShowInterSplash = remoteConfig.getBoolean("can_show_inter_splash")
    val canShowBannerSplash = remoteConfig.getBoolean("can_show_banner_splash")
    val canShowNativeLanguage = remoteConfig.getBoolean("can_show_native_language")
    val canShowNativeOnboarding = remoteConfig.getBoolean("can_show_native_onboarding")
    
    // Sau khi có config, bắt đầu load Splash ads
    loadSplashAds()
}
```

---

## 3. Load Interstitial Splash & Banner Splash (Đồng thời)

### Mục đích
Load hai loại ads cho màn Splash: Interstitial và Banner. Hai ads này được load đồng thời để tối ưu thời gian.

### Implementation

```kotlin
private fun loadSplashAds() {
    val interSplashLoaded = AtomicBoolean(false)
    val bannerSplashLoaded = AtomicBoolean(false)
    
    // Load Interstitial Splash
    loadInterstitialSplash { success ->
        interSplashLoaded.set(success)
        checkSplashAdsReady(interSplashLoaded.get(), bannerSplashLoaded.get())
    }
    
    // Load Banner Splash (đồng thời)
    loadBannerSplash { success ->
        bannerSplashLoaded.set(success)
        checkSplashAdsReady(interSplashLoaded.get(), bannerSplashLoaded.get())
    }
}

private fun loadInterstitialSplash(onComplete: (Boolean) -> Unit) {
    val config = InterstitialAdSplashConfig(
        idAds = BuildConfig.INTER_SPLASH_ID,
        idAdsPriority = BuildConfig.INTER_SPLASH_PRIORITY_ID,
        canShowAds = remoteConfig.getBoolean("can_show_inter_splash"),
        canReloadAds = true,
        timeDelay = 5000L,
        timeOut = 30000L,
        showReady = true,
        adPlacement = "inter_splash"
    )
    
    interAdSplashHelper = InterstitialAdSplashHelper(
        activity = this,
        lifecycleOwner = this,
        config = config
    ).apply {
        registerAdListener(object : InterstitialAdCallback {
            override fun onAdLoaded(data: ContentAd) {
                Log.d(TAG, "Interstitial Splash loaded")
                onComplete(true)
            }

            override fun onAdFailedToLoad(loadAdError: LoadAdError) {
                Log.e(TAG, "Interstitial Splash failed: ${loadAdError.message}")
                onComplete(false)
            }

            override fun onNextAction() {
                // Chuyển sang màn tiếp theo
            }

            override fun onAdClose() {
                // Ad đã đóng
            }

            override fun onInterstitialShow() {}
            override fun onAdClicked() {}
            override fun onAdImpression() {}
            override fun onAdFailedToShow(adError: AdError) {}
        })
    }
    
    // Request ads
    interAdSplashHelper.requestAds()
}

private fun loadBannerSplash(onComplete: (Boolean) -> Unit) {
    val config = BannerAdConfig(
        idAds = BuildConfig.BANNER_SPLASH_ID,
        idAdsPriority = BuildConfig.BANNER_SPLASH_PRIORITY_ID,
        canShowAds = remoteConfig.getBoolean("can_show_banner_splash"),
        canReloadAds = true,
        adPlacement = "banner_splash"
    )
    
    bannerSplashHelper = BannerAdHelper(
        activity = this,
        lifecycleOwner = this,
        config = config
    ).apply {
        setBannerContentView(frAdsBannerSplash)
        
        // Register listener để biết khi nào load xong
        // (Cần implement callback trong BannerAdHelper nếu chưa có)
    }
    
    bannerSplashHelper.requestAds(BannerAdParam.Request)
    // Giả sử có callback, nếu không thì set timeout
    onComplete(true) // Hoặc implement callback thực tế
}

private fun checkSplashAdsReady(interLoaded: Boolean, bannerLoaded: Boolean) {
    // Chờ cả hai ads load xong (hoặc timeout)
    if (interLoaded && bannerLoaded) {
        Log.d(TAG, "Both Splash ads loaded successfully")
        // Bắt đầu preload Native ads cho màn Language
        preloadLanguageNativeAds()
    }
    // Nếu một trong hai fail, vẫn tiếp tục flow sau timeout
}
```

---

## 4. Preload Native Ads cho màn Language

### Mục đích
Sau khi Splash ads load thành công, preload hai Native ads cho màn Language:
- `nativeLanguage1`: Hiển thị khi vào màn Language
- `nativeLanguage2`: Hiển thị khi user click chọn ngôn ngữ

### Implementation

```kotlin
private fun preloadLanguageNativeAds() {
    val canShowNativeLanguage = remoteConfig.getBoolean("can_show_native_language")
    
    if (!canShowNativeLanguage) {
        // Nếu không được phép show ads, skip preload
        return
    }
    
    // Preload Native Language 1
    NativeAdsManager.preload(
        context = this,
        adUnit = BuildConfig.NATIVE_LANGUAGE_1_ID,
        enableAd = canShowNativeLanguage,
        layout = R.layout.native_language_1,
        adPlacement = "native_language_1",
        buffer = 1
    )
    
    // Preload Native Language 2
    NativeAdsManager.preload(
        context = this,
        adUnit = BuildConfig.NATIVE_LANGUAGE_2_ID,
        enableAd = canShowNativeLanguage,
        layout = R.layout.native_language_2,
        adPlacement = "native_language_2",
        buffer = 1
    )
    
    Log.d(TAG, "Language Native ads preload started")
}
```

---

## 5. Hiển thị Native Ads tại màn Language

### Mục đích
Hiển thị Native ads tại màn Language theo flow:
1. Khi vào màn Language → hiển thị `nativeLanguage1`
2. Khi user click chọn ngôn ngữ → hiển thị `nativeLanguage2`
3. Sau khi `nativeLanguage2` hiển thị thành công → user click Done → chuyển sang màn Onboarding

### Implementation

#### 5.1. Khởi tạo Native Ad Helper tại màn Language

```kotlin
class LanguageActivity : AppCompatActivity() {
    
    private lateinit var nativeAdHelperLanguage1: NativeAdHelper
    private lateinit var nativeAdHelperLanguage2: NativeAdHelper
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_language)
        
        setupNativeAdLanguage1()
        setupNativeAdLanguage2()
        
        // Hiển thị Native Language 1 khi vào màn hình
        showNativeLanguage1()
    }
    
    private fun setupNativeAdLanguage1() {
        val config = NativeAdConfig(
            idAds = BuildConfig.NATIVE_LANGUAGE_1_ID,
            idAdsPriority = BuildConfig.NATIVE_LANGUAGE_1_PRIORITY_ID,
            canShowAds = remoteConfig.getBoolean("can_show_native_language"),
            canReloadAds = true,
            layoutId = R.layout.native_language_1,
            adPlacement = "native_language_1"
        )
        
        nativeAdHelperLanguage1 = NativeAdHelper(
            this,
            this,
            config
        ).apply {
            adVisibility = AdOptionVisibility.INVISIBLE
            setNativeContentView(frAdsNativeLanguage1)
            setShimmerLayoutView(shimmerContainerNativeLanguage1)
        }
    }
    
    private fun setupNativeAdLanguage2() {
        val config = NativeAdConfig(
            idAds = BuildConfig.NATIVE_LANGUAGE_2_ID,
            idAdsPriority = BuildConfig.NATIVE_LANGUAGE_2_PRIORITY_ID,
            canShowAds = remoteConfig.getBoolean("can_show_native_language"),
            canReloadAds = true,
            layoutId = R.layout.native_language_2,
            adPlacement = "native_language_2"
        )
        
        nativeAdHelperLanguage2 = NativeAdHelper(
            this,
            this,
            config
        ).apply {
            adVisibility = AdOptionVisibility.INVISIBLE
            setNativeContentView(frAdsNativeLanguage2)
            setShimmerLayoutView(shimmerContainerNativeLanguage2)
        }
    }
}
```

#### 5.2. Hiển thị Native Language 1 khi vào màn hình

```kotlin
private fun showNativeLanguage1() {
    // Lấy ad đã preload từ NativeAdsManager
    NativeAdsManager.getOrAwaitNative(
        lifecycleOwner = this,
        adUnit = BuildConfig.NATIVE_LANGUAGE_1_ID,
        layout = R.layout.native_language_1,
        adPlacement = "native_language_1",
        onResult = { contentAd ->
            if (contentAd != null) {
                // Sử dụng ad đã preload
                nativeAdHelperLanguage1.requestAds(NativeAdParam.Ready(contentAd))
            } else {
                // Nếu không có ad preload, request mới
                nativeAdHelperLanguage1.requestAds(NativeAdParam.Request)
            }
        }
    )
}
```

#### 5.3. Hiển thị Native Language 2 khi user chọn ngôn ngữ

```kotlin
private fun onLanguageSelected(language: String) {
    // Lưu ngôn ngữ đã chọn
    saveSelectedLanguage(language)
    
    // Hiển thị Native Language 2
    showNativeLanguage2()
}

private fun showNativeLanguage2() {
    NativeAdsManager.getOrAwaitNative(
        lifecycleOwner = this,
        adUnit = BuildConfig.NATIVE_LANGUAGE_2_ID,
        layout = R.layout.native_language_2,
        adPlacement = "native_language_2",
        onResult = { contentAd ->
            if (contentAd != null) {
                nativeAdHelperLanguage2.requestAds(NativeAdParam.Ready(contentAd))
            } else {
                nativeAdHelperLanguage2.requestAds(NativeAdParam.Request)
            }
        }
    )
    
    // Sau khi show Native Language 2 thành công, preload Native Onboarding
    // và cho phép user click Done
    nativeAdHelperLanguage2.registerAdListener(object : NativeAdCallback {
        override fun onAdLoaded(data: ContentAd) {
            // Ad đã load thành công, bắt đầu preload Native Onboarding
            preloadOnboardingNativeAd()
        }
        
        override fun onAdImpression() {
            // Ad đã hiển thị, enable nút Done
            enableDoneButton()
        }
        
        // ... các callback khác
    })
}
```

#### 5.4. Xử lý khi user click Done

```kotlin
private fun onDoneButtonClicked() {
    // Delay 2-3 giây trước khi chuyển màn
    Handler(Looper.getMainLooper()).postDelayed({
        navigateToOnboarding()
    }, 2500) // 2.5 giây
    
    // Native Onboarding đã được preload ở bước trước
}
```

---

## 6. Preload Native Ads cho màn Onboarding

### Mục đích
Preload Native ad cho màn Onboarding ngay sau khi Native Language 2 hiển thị thành công, để sẵn sàng khi user vào màn Onboarding.

### Implementation

```kotlin
private fun preloadOnboardingNativeAd() {
    val canShowNativeOnboarding = remoteConfig.getBoolean("can_show_native_onboarding")
    
    if (!canShowNativeOnboarding) {
        return
    }
    
    NativeAdsManager.preload(
        context = this,
        adUnit = BuildConfig.NATIVE_ONBOARDING_ID,
        enableAd = canShowNativeOnboarding,
        layout = R.layout.native_onboarding,
        adPlacement = "native_onboarding",
        buffer = 1
    )
    
    Log.d(TAG, "Onboarding Native ad preload started")
}
```

---

## 7. Hiển thị Native Ads tại màn Onboarding

### Mục đích
Hiển thị Native ad tại màn Onboarding sử dụng ad đã được preload.

### Implementation

```kotlin
class OnboardingActivity : AppCompatActivity() {
    
    private lateinit var nativeAdHelperOnboarding: NativeAdHelper
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_onboarding)
        
        setupNativeAdOnboarding()
        showNativeOnboarding()
    }
    
    private fun setupNativeAdOnboarding() {
        val config = NativeAdConfig(
            idAds = BuildConfig.NATIVE_ONBOARDING_ID,
            idAdsPriority = BuildConfig.NATIVE_ONBOARDING_PRIORITY_ID,
            canShowAds = remoteConfig.getBoolean("can_show_native_onboarding"),
            canReloadAds = true,
            layoutId = R.layout.native_onboarding,
            adPlacement = "native_onboarding"
        )
        
        nativeAdHelperOnboarding = NativeAdHelper(
            this,
            this,
            config
        ).apply {
            adVisibility = AdOptionVisibility.INVISIBLE
            setNativeContentView(frAdsNativeOnboarding)
            setShimmerLayoutView(shimmerContainerNativeOnboarding)
        }
    }
    
    private fun showNativeOnboarding() {
        // Lấy ad đã preload
        NativeAdsManager.getOrAwaitNative(
            lifecycleOwner = this,
            adUnit = BuildConfig.NATIVE_ONBOARDING_ID,
            layout = R.layout.native_onboarding,
            adPlacement = "native_onboarding",
            onResult = { contentAd ->
                if (contentAd != null) {
                    nativeAdHelperOnboarding.requestAds(NativeAdParam.Ready(contentAd))
                } else {
                    nativeAdHelperOnboarding.requestAds(NativeAdParam.Request)
                }
            }
        )
    }
}
```

---

## Sơ đồ luồng tổng quan

```
┌─────────────────┐
│  App Start      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Tier 1?  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
   YES       NO
    │         │
    ▼         │
┌─────────────────┐ │
│  UMP Consent    │ │
└────────┬────────┘ │
         │          │
         └────┬─────┘
              │
              ▼
┌─────────────────┐
│ Remote Config   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Load Splash Ads │
│ (Inter + Banner)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Preload Native  │
│ Language 1 & 2  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Show Native     │
│ Language 1      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ User Select     │
│ Language        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Show Native     │
│ Language 2      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Preload Native  │
│ Onboarding      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ User Click Done │
│ (Delay 2-3s)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Navigate to     │
│ Onboarding      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Show Native     │
│ Onboarding      │
└─────────────────┘
```

---

## Best Practices

### 1. Error Handling
- Luôn có fallback khi ads fail to load
- Không block user flow vì ads
- Log errors để debug

### 2. Performance
- Preload ads sớm nhất có thể
- Sử dụng buffer để có sẵn ads
- Load ads đồng thời khi có thể

### 3. User Experience
- Hiển thị shimmer/loading khi đợi ads
- Không delay quá lâu (timeout hợp lý)
- Smooth transition giữa các màn hình

### 4. Code Organization
- Tách logic ads vào các helper classes
- Sử dụng constants cho ad placements
- Centralized ad configuration

---

## Troubleshooting

### Ads không load
1. Kiểm tra UMP consent đã được xử lý chưa
2. Kiểm tra Remote Config có cho phép show ads không
3. Kiểm tra ad unit IDs có đúng không
4. Kiểm tra network connection

### Ads load nhưng không hiển thị
1. Kiểm tra `canShowAds` flag
2. Kiểm tra view container đã được set chưa
3. Kiểm tra lifecycle của Activity/Fragment
4. Kiểm tra ad đã được preload chưa

### Performance issues
1. Giảm số lượng ads preload cùng lúc
2. Tăng timeout nếu cần
3. Sử dụng lazy loading cho ads không quan trọng

---

## Tài liệu tham khảo

- [ads-doc.md](./ads-doc.md) - Tài liệu chi tiết về các ad helpers
- [InterstitialAdsController.kt](./InterstitialAdsController.kt) - Ví dụ về Interstitial ads
- [NativeAdsManager.kt](./NativeAdsManager.kt) - Native ads preload manager

