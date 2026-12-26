---
name: rn-harness-admob
description: Phase 7 — Smart AdMob ad placement analysis and integration. Guides user through manual ad unit creation.
allowed-tools: [Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion]
---

# rn-harness-admob — Phase 7: AdMob Integration

Integrate AdMob ads into the app. Analyze the app to determine the best ad strategy, then guide the user through manual ad unit creation and inject code automatically.

## Trigger

Called by the orchestrator as Phase 7.

## Input

- `docs/harness/plans/YYYY-MM-DD-prd.md` (PRD with ad placement strategy)
- `docs/harness/config.md` (AdMob settings)
- Actual project code (screens, navigation structure)

## Process

### Step 0: Skip Check

If `config.md` has `admob.enabled: false` → skip this phase entirely.

### Step 1: Analyze App for Ad Strategy

Read the actual project code to understand:
- **Screen count and types**: How many screens? Which are content-heavy vs action-heavy?
- **User flow**: What are the main navigation paths?
- **Content type**: List-based? Tool/utility? Media? Social?
- **Session pattern**: Quick in-and-out? Or long sessions?

Based on analysis, determine the optimal ad mix:

#### Banner Ads — DEFAULT: ALL SCREENS (unless excluded)

Banners go on **every screen** except where they harm UX:

**Include (banner on):**
- Home / main feed
- List screens
- Detail / content screens
- Profile / settings
- Search / explore
- Any screen where user spends time reading/browsing

**Exclude (no banner):**
- Login / signup / onboarding (first impression matters)
- Full-screen media playback (video, camera)
- Payment / checkout flow
- Modal dialogs
- Screens with keyboard-heavy input (forms with many fields)

Banner placement: **Bottom of SafeAreaView, above tab bar** (if tabs exist) or at screen bottom.

#### Interstitial Ads — Context-Aware Placement

Analyze navigation patterns and place interstitials at **natural transition points**:

| App Type | Best Interstitial Triggers |
|----------|---------------------------|
| **Content/News** | After reading 3+ articles, on back navigation from detail |
| **Utility/Tool** | After completing a task (save, export, convert) |
| **List/Directory** | After viewing 5+ detail pages in a session |
| **Game** | Between levels, after game over |
| **Social** | NOT recommended (disrupts social flow) |
| **E-commerce** | After adding to cart (NOT during checkout) |

**Frequency cap**: Max 1 interstitial per 3 minutes to avoid user annoyance.

#### Rewarded Ads — Value Exchange

Only add rewarded ads if the app has a clear value to offer:

| Scenario | Reward |
|----------|--------|
| Premium feature unlock (temporary) | 24h access to premium feature |
| Remove ads (temporary) | 1h ad-free experience |
| Extra content | Unlock bonus content/article |
| Tool usage limit | Extra uses of a limited feature |
| In-app currency | Bonus coins/points |

If no natural reward fits → **skip rewarded ads** (don't force them).

#### App Open Ads — Optional

Consider app open ads if:
- App has frequent cold starts (utility apps)
- Users return multiple times per day
- NOT for apps where quick access matters (timer, calculator)

If added: Show on cold start only, NOT on resume from background. Max 1 per 30 minutes.

### Step 2: Generate Ad Unit List

Based on analysis, create the specific list:

```markdown
## Required Ad Units

Based on app analysis: [App Type] with [N] screens

### Banner Ads (on [X]/[N] screens)
| Name | Placement |
|------|-----------|
| banner_home | Home tab bottom |
| banner_list | List screen bottom |
| banner_detail | Detail screen bottom |
| banner_profile | Profile screen bottom |
| banner_search | Search screen bottom |

### Interstitial (triggered at [context])
| Name | Trigger |
|------|---------|
| interstitial_transition | [specific trigger based on analysis] |

### Rewarded (if applicable)
| Name | Reward |
|------|--------|
| rewarded_premium | [specific reward] |

### Excluded Screens (no ads)
- login / signup (onboarding flow)
- [other excluded screens with reasons]
```

### Step 3: User Confirmation

AskUserQuestion:
```
Based on your app's structure, here's the recommended ad strategy:

BANNER ADS (on X/Y screens):
  [list of screens with banners]

INTERSTITIAL:
  [trigger description]

REWARDED:
  [reward description, or "Not recommended for this app type"]

EXCLUDED (no ads):
  [list with reasons]

Options:
1. Accept this strategy (recommended)
2. Modify — tell me what to change
3. Minimal — banners only, no interstitial/rewarded
4. Maximum — add all ad types everywhere possible

Which option? (1/2/3/4)
```

### Step 4: Manual Ad Unit Creation Guide

AskUserQuestion:
```
AdMob API does not support ad unit creation — you need to create them manually.

1. Go to https://apps.admob.com
2. Add your app (iOS + Android)
3. Create these ad units:

   iOS App:
   [list from Step 2]

   Android App:
   [same list]

4. Enter the Ad Unit IDs in this format:

   iOS App ID: ca-app-pub-XXXX~YYYY
   Android App ID: ca-app-pub-XXXX~ZZZZ

   [For each ad unit:]
   iOS [name]: ca-app-pub-XXXX/YYYY
   Android [name]: ca-app-pub-XXXX/ZZZZ

Type "skip" to use Google test ad IDs for now (replace before release).
```

### Step 5: Ad Unit ID Handling

**If user provides IDs:**
- Save to `docs/harness/config.md` `admob.ad_units`
- Insert real Ad Unit IDs into code

**If user types "skip":**
- Use Google test ad IDs:
  - iOS Banner: `ca-app-pub-3940256099942544/2435281174`
  - Android Banner: `ca-app-pub-3940256099942544/9214589741`
  - iOS Interstitial: `ca-app-pub-3940256099942544/4411468910`
  - Android Interstitial: `ca-app-pub-3940256099942544/1033173712`
  - iOS Rewarded: `ca-app-pub-3940256099942544/1712485313`
  - Android Rewarded: `ca-app-pub-3940256099942544/5224354917`
  - iOS App Open: `ca-app-pub-3940256099942544/5575463023`
  - Android App Open: `ca-app-pub-3940256099942544/9257395921`
- Implement `__DEV__` conditional for test/production ID switching

### Step 5.5: iOS SKAdNetwork Identifiers (ad attribution)

iOS 14+ attributes ad-driven installs via **SKAdNetwork**. If the network IDs aren't in `Info.plist`, iOS ad-revenue attribution and reporting are degraded — the app still runs and ads still show, but you lose install attribution. Google provides an **advised list** and the `react-native-google-mobile-ads` config plugin injects it via the `skAdNetworkItems` option.

1. Fetch the **current** advised identifiers (the list changes over time):
   https://developers.google.com/admob/ios/3p-skadnetworks
2. Populate `skAdNetworkItems` in the `react-native-google-mobile-ads` plugin block of `app.config.ts` (see generator scaffold). At minimum keep Google's own `cstr6suwn9.skadnetwork`; add the rest of the advised third-party IDs.
3. After `expo prebuild` (Phase 8), verify they landed:
   ```bash
   /usr/libexec/PlistBuddy -c "Print :SKAdNetworkItems" ios/*/Info.plist | head
   ```

> Do NOT hardcode a stale list permanently — refresh from Google's page around each release.

### Step 6: Implement Ad Code

#### 6a-prereq. UMP (User Messaging Platform) — REQUIRED for EU/UK users

Google requires consent collection (GDPR/ePrivacy) before showing personalized ads to users in the EU/UK/Switzerland. **Without UMP, your AdMob account can be flagged or revenue restricted.**

`react-native-google-mobile-ads` includes UMP support via `AdsConsent`. Implementation:

**Step 1**: Configure consent form in AdMob console (one-time, manual):
- Go to https://apps.admob.com → Privacy & messaging → GDPR
- Create a GDPR message
- Select "User consent (paid + unpaid)" mode
- Publish to all your apps

**Step 2**: Implement consent flow on app start.

`src/features/ads/lib/init-ads.ts`:
```typescript
import mobileAds, {
  AdsConsent,
  AdsConsentStatus,
  AdsConsentDebugGeography,
} from 'react-native-google-mobile-ads';

let started = false;

export async function initializeAds(): Promise<void> {
  // 두 번 들어오면 폼이 떠 있는 동안 ATT 가 뜬다. 한 번만 돌게 막는다.
  if (started) return;
  started = true;

  // 0. iOS 에서 ATT 를 이미 거부(denied·restricted)했으면 UMP 폼을 띄우지 않는다.
  //    추적을 거부한 사람에게 동의 폼을 또 보이면 Guideline 5.1.1(iv) 반려다.
  const attDenied =
    Platform.OS === 'ios' &&
    ['denied', 'restricted'].includes(
      (await getTrackingPermissionsAsync().catch(() => null))?.status ?? ''
    );

  // 1. Request UMP consent info update (10s timeout). 실패·타임아웃이면 아래
  //    getConsentInfo() 의 canRequestAds(이전 세션 값)로 진행한다.
  const consentInfo = await Promise.race([
    AdsConsent.requestInfoUpdate({
      // For testing in non-EU regions, simulate EU geography:
      debugGeography: __DEV__
        ? AdsConsentDebugGeography.EEA
        : AdsConsentDebugGeography.DISABLED,
      testDeviceIdentifiers: __DEV__ ? ['EMULATOR'] : [],
    }),
    sleep(10_000).then(() => null),
  ]).catch(() => null);

  // 2. Show consent form if required — this must finish before ATT
  if (
    !attDenied &&
    consentInfo?.isConsentFormAvailable &&
    consentInfo.status === AdsConsentStatus.REQUIRED
  ) {
    await AdsConsent.showForm();
    // 폼 닫힘 애니메이션이 끝나기 전에 ATT 를 띄우면 iOS 에서 투명 창이 남아
    // 앱 전체 터치가 먹통이 된다. 800ms → active 대기 → 300ms.
    await sleep(800);
    await whenActive();
    await sleep(300);
  }

  // 3. Check consent status (실패해도 SDK 가 이전 세션 값을 준다)
  const info = await AdsConsent.getConsentInfo();

  // 4. iOS ATT — only after the consent form is gone.
  //    AdMob 의 ATT 안내 메시지가 "다음 화면에서 '허용'을 탭하세요" 라고
  //    말하므로 순서가 뒤집히면 안내가 무의미해진다.
  //    ATT 얼럿은 앱이 active 일 때만 뜬다. 아직이면 한 번만 기다린다.
  //    ATT 를 이미 거부했거나, UMP(GDPR) 폼에서 개인화를 거부했으면
  //    (OBTAINED 인데 selectPersonalisedAds !== true) ATT 를 묻지 않는다 —
  //    같은 흐름에서 추적을 두 번 묻는 것도 5.1.1(iv) 다.
  let attAuthorized = true;
  if (Platform.OS === 'ios') {
    const declinedInUmp =
      info.status === AdsConsentStatus.OBTAINED &&
      !(await resolvePersonalized(info.status));
    if (attDenied || declinedInUmp) {
      attAuthorized = false;
    } else {
      await whenActive();
      const current = await getTrackingPermissionsAsync();
      const { status } =
        current.status === 'undetermined'
          ? await requestTrackingPermissionsAsync()
          : current;
      attAuthorized = status === 'granted';
    }
  }

  // 5. 개인화 판정 — ATT 를 허용하지 않았으면 비개인화(5.1.1(iv)).
  //    status 만 보면 안 된다: NOT_REQUIRED(GDPR 밖, 한국 등)는 개인화가 맞고,
  //    OBTAINED 는 "폼을 마쳤다"일 뿐이라 실제 선택은 getUserChoices 에서 읽는다.
  personalized = attAuthorized && (await resolvePersonalized(info.status));

  // 6. Initialize Mobile Ads SDK only after consent is resolved.
  //    광고 컴포넌트는 adsReady 를 기다린 뒤 로드한다.
  if (info.canRequestAds) {
    await mobileAds().initialize();
  }
  markReady(info.canRequestAds);
}

let personalized = false;
let readyResolve!: (ok: boolean) => void;
/** 광고를 로드하기 전에 await 한다. false 면 광고를 요청하지 않는다. */
export const adsReady = new Promise<boolean>((r) => (readyResolve = r));
function markReady(ok: boolean) { readyResolve(ok); }
/** 모든 광고 요청에 같은 값을 넣는다. */
export const isNonPersonalized = () => !personalized;

async function resolvePersonalized(status: AdsConsentStatus): Promise<boolean> {
  if (status === AdsConsentStatus.NOT_REQUIRED) return true;
  if (status !== AdsConsentStatus.OBTAINED) return false;
  try {
    return (await AdsConsent.getUserChoices()).selectPersonalisedAds === true;
  } catch {
    return false;
  }
}

const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

/** 앱이 foreground 로 올라올 때까지 기다린다. 이미 active 면 즉시 반환. */
function whenActive(): Promise<void> {
  if (AppState.currentState === 'active') return Promise.resolve();
  return new Promise((resolve) => {
    const sub = AppState.addEventListener('change', (state) => {
      if (state === 'active') {
        sub.remove();
        resolve();
      }
    });
  });
}
```

임포트에 다음이 필요하다:

```typescript
import { AppState, Platform } from 'react-native';
import {
  getTrackingPermissionsAsync,
  requestTrackingPermissionsAsync,
} from 'expo-tracking-transparency';
```

**Step 3**: Call `initializeAds()` once at app startup. ATT 는 이 함수 안에서
동의 폼 뒤에 이어서 요청한다 — **별도의 ATT 훅이나 타이머를 두지 않는다.**

`app/_layout.tsx` (Root layout):
```typescript
import { useEffect } from 'react';
import { initializeAds } from '@features/ads';

export default function RootLayout() {
  // UMP 동의 → (iOS) ATT → SDK 초기화. 순서가 이 함수 안에서 보장된다.
  useEffect(() => {
    void initializeAds().catch(console.warn);
  }, []);

  // ...
}
```

> **왜 타이머를 쓰지 않나.** 전에는 ATT 를 2초, UMP 를 2.5초 타이머로 띄웠다.
> 순서를 시간에 맡기면 경쟁이 된다 — ATT 얼럿이 조금만 늦어도 UMP 폼이 그
> 위에 겹쳐 두 개가 한꺼번에 뜬다. 실제로 출시된 앱에서 그렇게 나갔다
> (2026-08, 51개 앱 점검). 콜백으로 이어 붙이면 시간과 무관하게 순서가 선다.

**Step 4**: Allow users to revisit consent (Settings screen):
```typescript
// "Manage privacy preferences" button in settings
import { AdsConsent } from 'react-native-google-mobile-ads';

const handlePrivacyOptions = async () => {
  await AdsConsent.showPrivacyOptionsForm();
};
```

Required by Google: A user-accessible "manage privacy" option must exist in the app for users who already consented to be able to change their choice later.

**Step 5**: Update ad request based on consent.

Every ad request uses the single decision from `initializeAds()` (ATT not granted → non-personalized; `NOT_REQUIRED` → personalized). Do **not** use `status !== OBTAINED` — that makes every non-EEA user (e.g. all of Korea) non-personalized and cuts eCPM.
```typescript
// In AdBanner.tsx, useInterstitial.ts, etc. — load only after adsReady resolves true
const canRequestAds = await adsReady;
const requestNonPersonalizedAdsOnly = isNonPersonalized();

<BannerAd
  unitId={getAdUnitId('BANNER')}
  size={size}
  requestOptions={{ requestNonPersonalizedAdsOnly }}
/>
```

#### 6a. Ad Config

`src/shared/config/ads.ts`:
```typescript
import { Platform } from 'react-native';

const TEST_IDS = {
  BANNER: Platform.select({
    ios: 'ca-app-pub-3940256099942544/2435281174',
    android: 'ca-app-pub-3940256099942544/9214589741',
  }) ?? '',
  INTERSTITIAL: Platform.select({
    ios: 'ca-app-pub-3940256099942544/4411468910',
    android: 'ca-app-pub-3940256099942544/1033173712',
  }) ?? '',
  REWARDED: Platform.select({
    ios: 'ca-app-pub-3940256099942544/1712485313',
    android: 'ca-app-pub-3940256099942544/5224354917',
  }) ?? '',
  APP_OPEN: Platform.select({
    ios: 'ca-app-pub-3940256099942544/5575463023',
    android: 'ca-app-pub-3940256099942544/9257395921',
  }) ?? '',
};

const PRODUCTION_IDS = {
  BANNER: Platform.select({ ios: '...', android: '...' }) ?? '',
  INTERSTITIAL: Platform.select({ ios: '...', android: '...' }) ?? '',
  REWARDED: Platform.select({ ios: '...', android: '...' }) ?? '',
  APP_OPEN: Platform.select({ ios: '...', android: '...' }) ?? '',
};

export type TAdUnitKey = keyof typeof TEST_IDS;

export const getAdUnitId = (key: TAdUnitKey): string => {
  return __DEV__ ? TEST_IDS[key] : PRODUCTION_IDS[key];
};

// Hide all ads (for store screenshots)
export const isAdsHidden = (): boolean => {
  return process.env.EXPO_PUBLIC_HIDE_ADS === 'true';
};

// Interstitial frequency cap (ms)
export const INTERSTITIAL_MIN_INTERVAL = 3 * 60 * 1000; // 3 minutes
```

#### 6b. Ad Feature Module (FSD)

```
src/features/ads/
├── ui/
│   └── AdBanner.tsx              # Reusable banner (handles bottom safe area internally)
├── hooks/
│   ├── use-interstitial.ts       # Interstitial with frequency cap
│   ├── use-rewarded.ts           # Rewarded with callback
│   └── use-app-open-ad.ts        # App open ad (if applicable)
├── lib/
│   └── init-ads.ts               # UMP consent flow + mobileAds initialization
├── store/
│   └── ads.store.ts              # Ad state (last shown time, rewards)
├── types/
│   └── ads.types.ts
└── index.ts                      # barrel export
```

#### 6c. AdBanner Component (anchored to bottom edge — no gap)

**Common bug**: wrapping the banner inside `<SafeAreaView>` adds a bottom safe-area inset between the banner and the screen edge, leaving a visible gap above the home indicator. The correct pattern is for the banner component itself to consume the bottom safe area, so the banner sits flush against the home indicator with no gap.

```typescript
// src/features/ads/ui/AdBanner.tsx
import { useEffect, useState } from 'react';
import { View, useWindowDimensions } from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';
import { BannerAd, BannerAdSize } from 'react-native-google-mobile-ads';
import { getAdUnitId, isAdsHidden } from '@shared/config/ads';
import { adsReady, isNonPersonalized } from '../lib/init-ads';

/** Anchored adaptive banner height for a width (50–90pt). */
const bannerHeight = (width: number) =>
  Math.min(90, Math.max(50, Math.round((width * 50) / 320)));

export function AdBanner() {
  const [allowed, setAllowed] = useState<boolean | null>(null); // null = consent still running
  const insets = useSafeAreaInsets();
  const { width } = useWindowDimensions();

  useEffect(() => {
    let alive = true;
    void adsReady.then((ok) => {
      if (alive) setAllowed(ok);
    });
    return () => {
      alive = false;
    };
  }, []);

  // No ad will ever come (screenshots, consent denied): keep only the safe area.
  if (isAdsHidden() || allowed === false) return <View style={{ height: insets.bottom }} />;

  // The height is reserved before the ad loads and after a failure. A banner that arrives
  // late and pushes the tab bar up puts itself under a finger that was aiming at a tab.
  return (
    <View style={{ paddingBottom: insets.bottom }} className="bg-background">
      <View style={{ minHeight: bannerHeight(width) }} className="items-center">
        {allowed && (
          <BannerAd
            unitId={getAdUnitId('BANNER')}
            size={BannerAdSize.ANCHORED_ADAPTIVE_BANNER}
            requestOptions={{ requestNonPersonalizedAdsOnly: isNonPersonalized() }}
          />
        )}
      </View>
    </View>
  );
}
```

Why this works:
- The banner sits flush against the bottom; the inset below it fills the home indicator area
- **The banner's height is reserved from the first frame.** Without it a late banner shifts the tab bar and collects accidental taps, which AdMob treats as invalid traffic
- Requests wait for `adsReady` and use the one consent decision; hooks run before any early return

#### 6d. Interstitial and Rewarded Hooks

Both preload and only show an ad that is **already loaded**. Loading on tap makes the ad appear seconds later, over whatever screen the user has moved to.

```typescript
// src/features/ads/hooks/use-interstitial.ts
import { useCallback, useEffect, useRef } from 'react';
import { AdEventType, InterstitialAd } from 'react-native-google-mobile-ads';
import { getAdUnitId, INTERSTITIAL_MIN_INTERVAL, isAdsHidden } from '@shared/config/ads';
import { adsReady, isNonPersonalized } from '../lib/init-ads';

let lastShownAt = 0; // module level: a ref would restart the cap on every screen

export function useInterstitial() {
  const adRef = useRef<InterstitialAd | null>(null);
  const mounted = useRef(false);

  const load = useCallback(async () => {
    if (isAdsHidden() || !(await adsReady) || !mounted.current || adRef.current) return;
    const ad = InterstitialAd.createForAdRequest(getAdUnitId('INTERSTITIAL'), {
      requestNonPersonalizedAdsOnly: isNonPersonalized(),
    });
    adRef.current = ad;
    ad.addAdEventListener(AdEventType.ERROR, () => {
      if (adRef.current === ad) adRef.current = null; // the next show() asks again
    });
    ad.load();
  }, []);

  useEffect(() => {
    mounted.current = true;
    void load();
    return () => {
      mounted.current = false;
      adRef.current?.removeAllListeners();
      adRef.current = null;
    };
  }, [load]);

  /** Resolves when the ad has closed, or at once with `false` when none is ready. */
  const show = useCallback((): Promise<boolean> => {
    if (Date.now() - lastShownAt < INTERSTITIAL_MIN_INTERVAL) return Promise.resolve(false);
    const ad = adRef.current;
    if (!ad?.loaded) {
      void load();
      return Promise.resolve(false); // never pop an ad up seconds later
    }
    adRef.current = null; // one object, one show — a double tap finds nothing
    return new Promise((resolve) => {
      const finish = (shown: boolean) => {
        ad.removeAllListeners();
        resolve(shown);
        void load();
      };
      ad.addAdEventListener(AdEventType.OPENED, () => {
        lastShownAt = Date.now();
      });
      ad.addAdEventListener(AdEventType.CLOSED, () => finish(true));
      ad.addAdEventListener(AdEventType.ERROR, () => finish(false));
      ad.show().catch(() => finish(false));
    });
  }, [load]);

  return { show };
}
```

```typescript
// src/features/ads/hooks/use-rewarded.ts
import { useCallback, useEffect, useRef, useState } from 'react';
import { AdEventType, RewardedAd, RewardedAdEventType } from 'react-native-google-mobile-ads';
import { getAdUnitId, isAdsHidden } from '@shared/config/ads';
import { adsReady, isNonPersonalized } from '../lib/init-ads';

export type TRewardResult = 'earned' | 'skipped' | 'unavailable';

export function useRewarded() {
  const adRef = useRef<RewardedAd | null>(null);
  const mounted = useRef(false);
  const showing = useRef(false);
  const [ready, setReady] = useState(false);

  const load = useCallback(async () => {
    if (isAdsHidden() || !(await adsReady) || !mounted.current || adRef.current) return;
    const ad = RewardedAd.createForAdRequest(getAdUnitId('REWARDED'), {
      requestNonPersonalizedAdsOnly: isNonPersonalized(),
    });
    adRef.current = ad;
    ad.addAdEventListener(RewardedAdEventType.LOADED, () => setReady(true));
    ad.addAdEventListener(AdEventType.ERROR, () => {
      if (adRef.current === ad) adRef.current = null;
    });
    ad.load();
  }, []);

  useEffect(() => {
    mounted.current = true;
    void load();
    return () => {
      mounted.current = false;
      adRef.current?.removeAllListeners();
      adRef.current = null;
    };
  }, [load]);

  /** Answers once, after the ad has closed. Grant the reward only on 'earned'. */
  const show = useCallback((): Promise<TRewardResult> => {
    if (showing.current) return Promise.resolve('skipped'); // double tap
    const ad = adRef.current;
    if (!ad?.loaded) {
      void load();
      return Promise.resolve('unavailable');
    }
    adRef.current = null; // one object, one show
    showing.current = true;
    setReady(false);
    return new Promise((resolve) => {
      let earned = false;
      const finish = (result: TRewardResult) => {
        ad.removeAllListeners();
        showing.current = false;
        resolve(result);
        void load();
      };
      ad.addAdEventListener(RewardedAdEventType.EARNED_REWARD, () => {
        earned = true;
      });
      ad.addAdEventListener(AdEventType.CLOSED, () => finish(earned ? 'earned' : 'skipped'));
      ad.addAdEventListener(AdEventType.ERROR, () => finish('unavailable'));
      ad.show().catch(() => finish('unavailable'));
    });
  }, [load]);

  // `load` again when a screen or sheet with the button opens: a failed load is not retried by itself.
  return { ready, show, load };
}
```

#### 6e. Place Ads in Screens

For **every screen with banner** (from Step 2):

**CORRECT pattern** (no gap between banner and screen edge):
```tsx
<View className="flex-1 bg-background">
  <SafeAreaView edges={['top', 'left', 'right']} className="flex-1">
    <ScrollView className="flex-1">
      {/* Screen content */}
    </ScrollView>
  </SafeAreaView>
  {/* AdBanner handles its own bottom safe area internally */}
  <AdBanner />
</View>
```

**WRONG pattern** (causes the gap users complain about):
```tsx
<SafeAreaView className="flex-1 bg-background">
  <ScrollView className="flex-1">
    {/* content */}
  </ScrollView>
  <AdBanner />  {/* ← Banner is INSIDE SafeAreaView, gets pushed up by bottom inset */}
</SafeAreaView>
```

Key difference:
- Use `<View>` as the outer container, not `<SafeAreaView>`
- SafeAreaView wraps ONLY the content area with `edges={['top', 'left', 'right']}` (no bottom)
- AdBanner sits at the very bottom; its internal `paddingBottom: insets.bottom` handles the home indicator
- This makes the ad flush against the visible screen edge with no white gap

For **interstitial triggers**:
```tsx
const { show: showInterstitial } = useInterstitial();

const handleFinish = async () => {
  await showInterstitial(); // false at once when capped or not loaded
  router.back(); // navigate after the ad closes, not underneath it
};
```

For **rewarded**:
```tsx
const { ready, show, load } = useRewarded();

useEffect(() => void load(), [load]); // on the sheet/screen that has the button

const handleWatch = async () => {
  const result = await show();
  if (result === 'earned') grantReward(); // the only place that grants it
  if (result === 'unavailable') Alert.alert(t.adUnavailable);
};

<Button disabled={!ready} onPress={handleWatch} title={t.watchAd} />
```

### Step 7: Verify

```bash
npm run typecheck  # No AdMob type errors
npm run lint       # No errors
```

Git commit:
```bash
git add .
git commit -m "feat: integrate AdMob ads with smart placement strategy"
```

## Output

`docs/harness/handoff/admob-setup.md`:

```markdown
# AdMob Integration Report

## Ad Strategy
- App Type: [analyzed type]
- Banner Screens: [X]/[Y] screens
- Interstitial: [trigger description]
- Rewarded: [reward or "skipped"]
- App Open: [yes/no]

## Ad Units
| Name | Format | iOS ID | Android ID | Status |
|------|--------|--------|------------|--------|
| banner | Banner | ... | ... | [real/test] |
| interstitial | Interstitial | ... | ... | [real/test] |
| rewarded | Rewarded | ... | ... | [real/test] |

## Excluded Screens
| Screen | Reason |
|--------|--------|
| login | Onboarding flow |
| signup | Onboarding flow |

## Files Created/Modified
- src/shared/config/ads.ts
- src/features/ads/**
- app.config.ts
- [Modified screen files]

## Notes
[If using test IDs: Replace before release]
```

## State Update

```yaml
current_phase: acceptance
next_role: rn-harness-acceptance   # Phase 7.5 human gate before build (skip handled inside that skill if skip_acceptance)
```

## HARD GATES

- `react-native-google-mobile-ads` must be installed
- `app.config.ts` must have AdMob plugin config
- iOS `skAdNetworkItems` populated from Google's advised list (SKAdNetwork attribution) — verify in `Info.plist` after prebuild
- Test/production ID switching logic required (`__DEV__` conditional)
- All ad code must follow FSD structure (`features/ads/`)
- Banner on ALL screens except explicitly excluded ones
- Interstitial frequency cap (min 3 minutes) MANDATORY
- No ads on login/signup/onboarding screens
- No ads on payment/checkout screens
- **AdBanner uses `useSafeAreaInsets` internally for bottom padding** (no gap between ad and screen edge)
- **Outer container is `<View>` not `<SafeAreaView>`** when AdBanner is at the bottom
- **Banner height is reserved before the ad loads** — nothing on the screen moves when it arrives
- Rewards are granted only on `EARNED_REWARD`, once, and a missing ad is told to the user
- Automated tests never tap a real ad: use test IDs, and in release builds check the tap target first
- SafeAreaView wraps content with `edges={['top', 'left', 'right']}` only — bottom is handled by AdBanner
- **UMP consent flow MANDATORY** (`AdsConsent.requestInfoUpdate` → `AdsConsent.showForm` → `mobileAds().initialize()`)
- **AdMob console must have a published GDPR message** (manual one-time setup)
- Privacy options entry point in app settings (`AdsConsent.showPrivacyOptionsForm`)
- `mobileAds().initialize()` MUST NOT be called before `AdsConsent.requestInfoUpdate` resolves
