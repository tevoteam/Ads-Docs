# Interstitial Ad Flow Guide

Hướng dẫn chi tiết về luồng cấu hình, request và hiển thị Interstitial Ads sử dụng `InterstitialAdsController`.

## Tổng quan luồng

Luồng xử lý Interstitial Ads được thực hiện theo 3 bước tuần tự và bắt buộc:

1. **Config Interstitial Ads** (Bắt buộc - phải gọi đầu tiên)
2. **Request Interstitial Ads** (Tùy chọn - có thể preload trước một màn hình)
3. **Show Interstitial Ads** (Chỉ gọi sau khi đã request ads trước đó)

---

## 1. Config Interstitial Ads (BẮT BUỘC)

### Mục đích
Cấu hình Interstitial Ads với các thông tin cần thiết như Ad Unit ID, permission hiển thị ads, và các settings khác. **Hàm này PHẢI được gọi trước tất cả các hàm khác**.

### Khi nào gọi
- Gọi một lần duy nhất khi khởi tạo app (thường trong `Application.onCreate()` hoặc `SplashActivity`)
- Gọi ngay sau khi đã load Remote Config để có `canShowAds` flag chính xác
- Phải hoàn tất trước khi gọi bất kỳ hàm nào khác trong `InterstitialAdsController`

### Implementation

```kotlin
class MainApplication : Application() {
    
    override fun onCreate() {
        super.onCreate()
        
        // 1. Khởi tạo Tevo Ads SDK trước
        initTevoAdsSDK()
        
        // 2. Load Remote Config để lấy canShowAds flag
        loadRemoteConfig {
            // 3. Config Interstitial Ads sau khi có Remote Config
            configInterstitialAds()
        }
    }
    
    private fun configInterstitialAds() {
        // BẮT BUỘC: Phải có Context hợp lệ
        InterstitialAdsController.configInterAds(applicationContext)
        
        Log.d(TAG, "Interstitial Ads configured successfully")
    }
    
    private fun loadRemoteConfig(onComplete: () -> Unit) {
        // Load Remote Config từ Firebase hoặc server
        // Sau khi load xong, lưu canShowAds vào SharePrefUtils
        // với key: AdsConstant.I001
        
        remoteConfig.fetchAndActivate()
            .addOnCompleteListener { task ->
                if (task.isSuccessful) {
                    val canShowAds = remoteConfig.getBoolean("can_show_inter_home")
                    SharePrefUtils.putBoolean(AdsConstant.I001, canShowAds)
                    Log.d(TAG, "Remote Config loaded: canShowAds = $canShowAds")
                } else {
                    // Fallback: mặc định cho phép show ads nếu load fail
                    SharePrefUtils.putBoolean(AdsConstant.I001, true)
                    Log.e(TAG, "Remote Config failed, using default: canShowAds = true")
                }
                onComplete()
            }
    }
}
```

### Chi tiết tham số Config

```kotlin
InterstitialAdConfig(
    idAds = BuildConfig.I001,                                    // Ad Unit ID từ BuildConfig
    canShowAds = SharePrefUtils.getBoolean(AdsConstant.I001, true), // Flag từ Remote Config
    canReloadAds = false,                                        // Không tự động reload sau khi show
    showByTime = 1,                                              // Số lần show (1 lần)
    adPlacement = "inter_home"                                   // Placement để tracking
)
```

### Lưu ý quan trọng

⚠️ **MANDATORY RULES:**
- ✅ Phải gọi `configInterAds()` TRƯỚC bất kỳ hàm nào khác
- ✅ Context không được null (sẽ return sớm nếu null)
- ✅ Nên gọi sau khi có Remote Config để `canShowAds` chính xác
- ✅ Chỉ cần gọi một lần trong suốt vòng đời app
- ❌ Không được skip bước này
- ❌ Không được gọi trong lifecycle callback của Activity (trừ khi là Splash/Application)

### Error Handling

```kotlin
private fun configInterstitialAds() {
    val context = applicationContext
    
    if (context == null) {
        Log.e(TAG, "Context is null, cannot config Interstitial Ads")
        return
    }
    
    try {
        InterstitialAdsController.configInterAds(context)
        Log.d(TAG, "✅ Interstitial Ads configured")
    } catch (e: Exception) {
        Log.e(TAG, "❌ Failed to config Interstitial Ads: ${e.message}", e)
        // Có thể retry hoặc fallback logic
    }
}
```

---

## 2. Request Interstitial Ads (TÙY CHỌN - PRELOAD)

### Mục đích
Request Interstitial Ads trước để có sẵn ads khi cần hiển thị. Việc preload giúp:
- Giảm delay khi hiển thị ads
- Tăng fill rate
- Cải thiện user experience

### Khi nào gọi
- **Preload sớm**: Gọi ở màn hình trước màn hình cần show ads (ví dụ: request ở Home để show ở NextScreen)
- **Preload sau Config**: Có thể gọi ngay sau `configInterAds()` để có ads sẵn sàng
- **Re-request sau khi show**: Gọi lại trong callback `onAdClose()` để có ads sẵn cho lần show tiếp theo

### Implementation

#### 2.1. Preload ngay sau Config (Khuyến nghị)

```kotlin
class MainApplication : Application() {
    
    override fun onCreate() {
        super.onCreate()
        
        initTevoAdsSDK()
        loadRemoteConfig {
            configInterstitialAds()
            
            // Preload ads ngay sau config
            requestInterstitialAds()
        }
    }
    
    private fun requestInterstitialAds() {
        InterstitialAdsController.requestInter(applicationContext)
    }
}
```

#### 2.2. Preload ở màn hình trước

```kotlin
class HomeActivity : AppCompatActivity() {
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_home)
        
        // Preload Interstitial Ads để sẵn sàng cho NextScreen
        preloadInterstitialForNextScreen()
    }
    
    private fun preloadInterstitialForNextScreen() {
        // Request ads trước một màn hình để có sẵn khi cần
        InterstitialAdsController.requestInter(this)
        
        Log.d(TAG, "Interstitial Ads requested for next screen")
    }
    
    private fun navigateToNextScreen() {
        // Ads đã được preload, sẽ có sẵn khi show ở NextScreen
        startActivity(Intent(this, NextScreenActivity::class.java))
    }
}
```

#### 2.3. Re-request sau khi show (Trong onAdClose callback)

```kotlin
// Xem phần 3. Show Interstitial Ads để thấy cách re-request trong callback
```

### Chi tiết callback

```kotlin
InterstitialAdsController.requestInter(context)

// Tương đương với:

InterstitialAdsHelper.getInstance(INTER_ALL)
    .requestInterAds(context, object : InterstitialAdRequestCallBack {
        override fun onAdLoaded(data: ContentAd) {
            // ✅ Ads đã load thành công, sẵn sàng để show
            Log.i(TAG, "✅ Interstitial Ad loaded successfully")
        }

        override fun onAdFailedToLoad(loadAdError: LoadAdError) {
            // ❌ Ads load failed
            Log.e(TAG, "❌ Interstitial Ad failed to load: ${loadAdError.message}")
            // Có thể retry sau một khoảng thời gian
        }
    })
```

### Lưu ý quan trọng

⚠️ **BEST PRACTICES:**
- ✅ Nên preload sớm để có ads sẵn sàng
- ✅ Re-request trong `onAdClose()` để có ads cho lần tiếp theo
- ✅ Có thể gọi nhiều lần (nhưng không cần thiết nếu ads đã loaded)
- ✅ Context phải hợp lệ và không null
- ⚠️ Ads sẽ expire sau một thời gian, nên re-request thường xuyên
- ⚠️ Nếu `canShowAds = false` trong config, ads vẫn có thể load nhưng sẽ không show được

### Error Handling & Retry Logic

```kotlin
private fun requestInterstitialAdsWithRetry(context: Context, retryCount: Int = 0) {
    InterstitialAdsController.requestInter(context)
    
    // Note: Hiện tại InterstitialAdsController không expose callback,
    // nên không thể implement retry trực tiếp.
    // Nếu cần retry, phải sử dụng InterstitialAdsHelper trực tiếp.
    
    InterstitialAdsHelper.getInstance(InterstitialAdsController.INTER_ALL)
        .requestInterAds(context, object : InterstitialAdRequestCallBack {
            override fun onAdLoaded(data: ContentAd) {
                Log.d(TAG, "✅ Ad loaded on attempt ${retryCount + 1}")
            }

            override fun onAdFailedToLoad(loadAdError: LoadAdError) {
                Log.e(TAG, "❌ Ad failed on attempt ${retryCount + 1}")
                
                if (retryCount < 3) {
                    // Retry sau 5 giây
                    Handler(Looper.getMainLooper()).postDelayed({
                        requestInterstitialAdsWithRetry(context, retryCount + 1)
                    }, 5000)
                } else {
                    Log.e(TAG, "Max retry reached, giving up")
                }
            }
        })
}
```

---

## 3. Show Interstitial Ads (SAU KHI ĐÃ REQUEST)

### Mục đích
Hiển thị Interstitial Ad cho người dùng. **Chỉ gọi sau khi đã request ads trước đó**.

### Khi nào gọi
- Khi user navigate sang màn hình mới (ví dụ: sau khi click button "Next")
- Khi user thực hiện một action quan trọng (ví dụ: download, share)
- Sau một khoảng thời gian nhất định (theo interval)
- **LƯU Ý**: Ads phải đã được request và loaded trước đó

### Implementation

#### 3.1. Show khi navigate sang màn hình mới

```kotlin
class HomeActivity : AppCompatActivity() {
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_home)
        
        // Preload ads cho NextScreen
        InterstitialAdsController.requestInter(this)
    }
    
    private fun onNextButtonClicked() {
        // Show Interstitial Ad trước khi navigate
        InterstitialAdsController.forceShowInter(
            activity = this,
            lifecycleOwner = this,
            onAction = {
                // Callback này được gọi sau khi:
                // - Ads đã đóng (onAdClose)
                // - Ads không được hiển thị (do interval hoặc fail)
                navigateToNextScreen()
            }
        )
    }
    
    private fun navigateToNextScreen() {
        startActivity(Intent(this, NextScreenActivity::class.java))
        finish()
    }
}
```

#### 3.2. Show với interval check

```kotlin
class NextScreenActivity : AppCompatActivity() {
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_next_screen)
        
        // Hiển thị ads khi vào màn hình (nếu đã qua interval)
        showInterstitialIfNeeded()
        
        // Re-request ads để sẵn sàng cho lần tiếp theo
        InterstitialAdsController.requestInter(this)
    }
    
    private fun showInterstitialIfNeeded() {
        InterstitialAdsController.forceShowInter(
            activity = this,
            lifecycleOwner = this,
            onAction = {
                // Ads đã show hoặc skipped, tiếp tục flow bình thường
                Log.d(TAG, "Interstitial flow completed")
            }
        )
    }
}
```

#### 3.3. Show với full callback handling

```kotlin
private fun showInterstitialWithFullCallback() {
    // Lưu ý: forceShowInter đã có sẵn callback, 
    // nhưng để xem chi tiết flow, ta có thể trace như sau:
    
    InterstitialAdsController.forceShowInter(
        activity = this,
        lifecycleOwner = this,
        onAction = {
            // Được gọi trong 2 trường hợp:
            // 1. onAdClose() - Ads đã đóng
            // 2. onNextAction() - Next action được trigger
            // 3. Ads không được show (do interval hoặc Activity null)
            
            Log.d(TAG, "✅ Action callback triggered")
            
            // Re-request ads cho lần tiếp theo
            InterstitialAdsController.requestInter(this)
        }
    )
    
    // Flow bên trong forceShowInter:
    // 1. Check interval (25 giây)
    // 2. Nếu đã qua interval hoặc chưa show lần nào:
    //    - Call forceShowInterstitial() của InterstitialAdsHelper
    //    - Show ads với các callbacks:
    //      * onInterstitialShow() - Ads bắt đầu hiển thị
    //      * onAdImpression() - Ads được impression
    //      * onAdClicked() - User click vào ads
    //      * onAdClose() - Ads đóng → update lastTimeInterShowed → requestInter → onAction()
    //      * onAdFailedToShow() - Ads fail to show
    //      * onNextAction() - Next action → onAction()
    // 3. Nếu chưa qua interval: Gọi onAction() trực tiếp (skip show)
}
```

### Chi tiết interval logic

```kotlin
// Trong InterstitialAdsController:
var lastTimeInterShowed = 0L           // Thời điểm show ads lần cuối
private val INTERVAL = 25_000L          // Interval: 25 giây

fun forceShowInter(...) {
    val isElapsed = lastTimeInterShowed == 0L || 
                    System.currentTimeMillis() - lastTimeInterShowed >= INTERVAL
    
    if (isElapsed) {
        // ✅ Đã qua interval → Show ads
        showInterstitial()
    } else {
        // ❌ Chưa qua interval → Skip show, gọi onAction ngay
        onAction()
    }
}
```

### Chi tiết callback flow

```kotlin
// Khi ads được show thành công:

1. onInterstitialShow()
   └─> Ads bắt đầu hiển thị trên màn hình

2. onAdImpression()
   └─> Ads được impression (đếm revenue)

3. onAdClose() (User đóng ads)
   ├─> Update lastTimeInterShowed = System.currentTimeMillis()
   ├─> Request ads mới: requestInter(activity)
   └─> Gọi onAction() callback

4. onNextAction() (Next action được trigger)
   └─> Gọi onAction() callback

// Khi ads fail to show:

5. onAdFailedToShow(adError: AdError)
   └─> Ads không thể hiển thị (có thể do chưa loaded hoặc lỗi khác)
   └─> onAction() KHÔNG được gọi tự động (cần xử lý riêng)
```

### Lưu ý quan trọng

⚠️ **MANDATORY RULES:**
- ✅ **PHẢI** đã gọi `configInterAds()` trước đó
- ✅ **NÊN** đã gọi `requestInter()` trước đó để có ads sẵn sàng
- ✅ Activity không được null
- ✅ LifecycleOwner phải hợp lệ
- ⚠️ Ads chỉ show nếu đã qua interval 25 giây kể từ lần show trước
- ⚠️ Nếu `canShowAds = false`, ads sẽ không được hiển thị
- ⚠️ onAction() luôn được gọi, dù ads có show hay không

### Error Handling

```kotlin
private fun showInterstitialSafely() {
    // Check prerequisites
    if (!isInterstitialConfigured()) {
        Log.e(TAG, "Interstitial not configured, skipping show")
        onActionWithoutAds()
        return
    }
    
    // Check Activity state
    if (isFinishing || isDestroyed) {
        Log.w(TAG, "Activity is finishing/destroyed, cannot show ads")
        onActionWithoutAds()
        return
    }
    
    // Show ads
    InterstitialAdsController.forceShowInter(
        activity = this,
        lifecycleOwner = this,
        onAction = {
            // Success path
            onActionAfterAds()
        }
    )
}

private fun isInterstitialConfigured(): Boolean {
    // Kiểm tra xem đã config chưa
    // Có thể check bằng cách xem SharePrefUtils có key AdsConstant.I001 không
    return SharePrefUtils.contains(AdsConstant.I001)
}

private fun onActionWithoutAds() {
    // Action khi không có ads
    navigateToNextScreen()
}

private fun onActionAfterAds() {
    // Action sau khi ads đã show/close
    navigateToNextScreen()
}
```

---

## Complete Flow Example

### Scenario: Show Interstitial khi user navigate từ Home → Detail

```kotlin
// ============================================
// STEP 1: Application.onCreate() - Config
// ============================================
class MainApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        initTevoAdsSDK()
        loadRemoteConfig {
            // ✅ BƯỚC 1: Config Interstitial Ads (BẮT BUỘC)
            InterstitialAdsController.configInterAds(applicationContext)
            
            // ✅ BƯỚC 2: Preload ads sớm
            InterstitialAdsController.requestInter(applicationContext)
        }
    }
}

// ============================================
// STEP 2: HomeActivity - Preload cho Detail
// ============================================
class HomeActivity : AppCompatActivity() {
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_home)
        
        // Preload ads cho Detail screen
        InterstitialAdsController.requestInter(this)
    }
    
    private fun onItemClicked(item: Item) {
        // ✅ BƯỚC 3: Show Interstitial trước khi navigate
        InterstitialAdsController.forceShowInter(
            activity = this,
            lifecycleOwner = this,
            onAction = {
                // Sau khi ads đóng, navigate sang Detail
                navigateToDetail(item)
            }
        )
    }
    
    private fun navigateToDetail(item: Item) {
        val intent = Intent(this, DetailActivity::class.java).apply {
            putExtra("item", item)
        }
        startActivity(intent)
    }
}

// ============================================
// STEP 3: DetailActivity - Re-request cho lần sau
// ============================================
class DetailActivity : AppCompatActivity() {
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_detail)
        
        // Re-request ads cho lần show tiếp theo
        InterstitialAdsController.requestInter(this)
    }
    
    private fun onBackPressed() {
        // Có thể show ads khi back nếu muốn
        InterstitialAdsController.forceShowInter(
            activity = this,
            lifecycleOwner = this,
            onAction = {
                finish()
            }
        )
    }
}
```

---

## Flow Diagram

```
┌─────────────────────────────────────────┐
│      Application.onCreate()             │
│  ┌───────────────────────────────────┐  │
│  │  1. Init Tevo Ads SDK            │  │
│  └──────────────┬────────────────────┘  │
│                 │                        │
│                 ▼                        │
│  ┌───────────────────────────────────┐  │
│  │  2. Load Remote Config            │  │
│  │     → Lưu canShowAds flag         │  │
│  └──────────────┬────────────────────┘  │
│                 │                        │
│                 ▼                        │
│  ┌───────────────────────────────────┐  │
│  │  3. Config Interstitial Ads ✅    │  │
│  │     configInterAds(context)       │  │
│  └──────────────┬────────────────────┘  │
│                 │                        │
│                 ▼                        │
│  ┌───────────────────────────────────┐  │
│  │  4. Request Interstitial Ads ✅   │  │
│  │     requestInter(context)         │  │
│  └──────────────┬────────────────────┘  │
└─────────────────┼────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│      HomeActivity                       │
│  ┌───────────────────────────────────┐  │
│  │  Preload: requestInter() ✅       │  │
│  └──────────────┬────────────────────┘  │
│                 │                        │
│                 ▼                        │
│  ┌───────────────────────────────────┐  │
│  │  User click item →                │  │
│  │  forceShowInter() ✅              │  │
│  │    ├─ Check interval (25s)        │  │
│  │    ├─ If elapsed → Show ads       │  │
│  │    └─ onAdClose() →               │  │
│  │         ├─ Update lastTime        │  │
│  │         ├─ requestInter()         │  │
│  │         └─ onAction() → Navigate  │  │
│  └──────────────┬────────────────────┘  │
└─────────────────┼────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│      DetailActivity                     │
│  ┌───────────────────────────────────┐  │
│  │  Re-request: requestInter() ✅    │  │
│  │  (Để sẵn sàng cho lần tiếp theo)  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

---

## Best Practices

### ✅ DO's

1. **Luôn config trước**
   ```kotlin
   // ✅ Đúng
   configInterAds(context)
   requestInter(context)
   forceShowInter(...)
   ```

2. **Preload sớm**
   ```kotlin
   // ✅ Preload ở màn hình trước
   class HomeActivity {
       onCreate() {
           requestInter(this) // Preload cho Detail
       }
   }
   ```

3. **Re-request sau khi show**
   ```kotlin
   // ✅ Re-request trong onAdClose callback
   forceShowInter(..., onAction = {
       requestInter(activity) // Cho lần tiếp theo
   })
   ```

4. **Handle Activity lifecycle**
   ```kotlin
   // ✅ Check Activity state
   if (!isFinishing && !isDestroyed) {
       forceShowInter(this, this, ...)
   }
   ```

5. **Logging để debug**
   ```kotlin
   // ✅ Log các bước quan trọng
   Log.d(TAG, "Config interstitial ads")
   Log.d(TAG, "Request interstitial ads")
   Log.d(TAG, "Show interstitial ads")
   ```

### ❌ DON'Ts

1. **Không skip config**
   ```kotlin
   // ❌ SAI - Thiếu config
   requestInter(context)
   forceShowInter(...)
   ```

2. **Không show khi chưa request**
   ```kotlin
   // ❌ SAI - Chưa request ads
   configInterAds(context)
   forceShowInter(...) // Ads chưa ready
   ```

3. **Không show trên Activity đã destroy**
   ```kotlin
   // ❌ SAI
   override fun onDestroy() {
       forceShowInter(this, this, ...) // Activity đã destroy
   }
   ```

4. **Không gọi config nhiều lần không cần thiết**
   ```kotlin
   // ❌ Không cần thiết
   override fun onResume() {
       configInterAds(context) // Chỉ cần 1 lần trong Application
   }
   ```

5. **Không ignore interval**
   ```kotlin
   // ⚠️ Lưu ý: Interval 25s là built-in
   // Không thể bypass, phải chờ đủ thời gian
   ```

---

## Troubleshooting

### ❓ Ads không hiển thị

**Nguyên nhân có thể:**
1. Chưa gọi `configInterAds()` trước
2. Chưa gọi `requestInter()` trước khi show
3. Ads chưa loaded (check `onAdLoaded` callback)
4. Chưa qua interval 25 giây
5. `canShowAds = false` trong Remote Config
6. Activity đã destroy hoặc finishing

**Cách debug:**
```kotlin
// 1. Check config
Log.d(TAG, "Is configured: ${SharePrefUtils.contains(AdsConstant.I001)}")
Log.d(TAG, "canShowAds: ${SharePrefUtils.getBoolean(AdsConstant.I001, false)}")

// 2. Check interval
Log.d(TAG, "Last showed: ${InterstitialAdsController.lastTimeInterShowed}")
Log.d(TAG, "Time since last: ${System.currentTimeMillis() - InterstitialAdsController.lastTimeInterShowed}")

// 3. Check Activity state
Log.d(TAG, "Is finishing: $isFinishing")
Log.d(TAG, "Is destroyed: $isDestroyed")
```

### ❓ Ads load failed

**Nguyên nhân có thể:**
1. Network issue
2. Invalid Ad Unit ID
3. Ad quota exceeded
4. App not published on Google Play (test ads)

**Cách xử lý:**
```kotlin
// Sử dụng InterstitialAdsHelper trực tiếp để có callback
InterstitialAdsHelper.getInstance(InterstitialAdsController.INTER_ALL)
    .requestInterAds(context, object : InterstitialAdRequestCallBack {
        override fun onAdFailedToLoad(loadAdError: LoadAdError) {
            Log.e(TAG, "Load error: ${loadAdError.code} - ${loadAdError.message}")
            
            // Retry logic hoặc fallback
            when (loadAdError.code) {
                AdRequest.ERROR_CODE_NETWORK_ERROR -> {
                    // Retry sau khi có network
                }
                AdRequest.ERROR_CODE_NO_FILL -> {
                    // Không có ads, skip
                }
                else -> {
                    // Other errors
                }
            }
        }
    })
```

### ❓ onAction() không được gọi

**Nguyên nhân:**
- `onAdFailedToShow()` xảy ra nhưng không trigger `onAction()`
- Cần handle riêng trong callback

**Cách xử lý:**
```kotlin
// Sử dụng InterstitialAdsHelper để có full control
InterstitialAdsHelper.getInstance(InterstitialAdsController.INTER_ALL)
    .forceShowInterstitial(activity, lifecycleOwner, 
        object : InterstitialAdShowCallBack {
            override fun onAdFailedToShow(adError: AdError) {
                // Handle error và gọi action manually
                Log.e(TAG, "Failed to show: ${adError.message}")
                onActionAfterAds()
            }
            
            override fun onAdClose() {
                InterstitialAdsController.requestInter(activity)
                onActionAfterAds()
            }
            
            override fun onNextAction() {
                onActionAfterAds()
            }
            
            // ... other callbacks
        }
    )
```

---

## Summary Checklist

### ✅ Khi implement Interstitial Ads, đảm bảo:

- [ ] Đã gọi `configInterAds(context)` trong Application/Splash (bắt buộc)
- [ ] Đã load Remote Config và lưu `canShowAds` flag
- [ ] Đã gọi `requestInter(context)` trước khi show (khuyến nghị)
- [ ] Đã kiểm tra Activity state trước khi show
- [ ] Đã hiểu interval logic (25 giây)
- [ ] Đã implement re-request trong `onAdClose()` callback
- [ ] Đã handle error cases (failed to load, failed to show)
- [ ] Đã test flow đầy đủ (config → request → show)
- [ ] Đã log các bước để debug

---

## Tài liệu tham khảo

- [InterstitialAdsController.kt](./InterstitialAdsController.kt) - Source code implementation
- [ads-doc.md](./ads-doc.md) - Tài liệu tổng quan về Tevo Ads SDK
- [flow.md](./flow.md) - Luồng tổng quan về ads trong app

