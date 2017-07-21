# Kotlin으로 안드로이드 개발
Kotlin은 안드로이드 앱 개발에 아주 적합하다. 현대 언어(modern language)의 모든 장점들을 별다른 제약사항 없이 안드로이드 플랫폼에 적용했다.
* **호환성(Compatibility)**: Kotlin은 JDK 6와 완벽히 호환되며, Kotlin 앱은 오래된 안드로이드 단말에서도 동작되는 것을 보장한다. Kotlin tool은 Android Studio에서 완벽히 제공되고 Android build system과 호환된다.
* **성능(Performance)**: Kotlin 앱은 자바 앱과 매우 유사한 bytecode 구조를 가지고 있어서 동등한 속도로 실행된다. Kotiln은 Inline function을 제공함으로써, 람다(lamdas)를 사용하는 코드는 가끔 Java로 작성된 동일한 코드보다도 빠르게 실행된다.
* **상호운용성(Interoperability)**: Kotiln은 Java와 100% 상호운용이 가능하다, Kotlin 앱에서 기존의 모든 Android 라이브러리 사용이 가능하다. Annotation processing도 포함되기 때문에 Databinding 과 Dagger도 동작한다.
* **차지하는공간(Footprint)**: Kotlin은 아주 작은 runtime 라이브러리를 가지고 있고 ProGuard로 인해 더 작아질 수 있다. [실제 앱](https://blog.gouline.net/kotlin-production-tales-62b56057dc8a)(real application)에서 Kotlin runtime은 오직 몇 백 개의 method들과 100K 미만의 사이즈를 .apk 파일에 추가한다.
* **컴파일 시간(Compilation Time)**: Kotlin은 효과적인 증분컴파일(imcrement compilation)을 제공한다. 그래서 clean build에서 추가적인 오버해드가 발생할때, [ 증분빌드(incremental builds)는 보통 Java보다 빠르다](https://medium.com/keepsafe-engineering/kotlin-vs-java-compilation-speed-e6c174b39b5d).
* **학습곡선(Learning Curve)**: Java 개발자들은 Kotlin을 배우기가 매우 쉽다. Java->Kotlin 자동 컨버터(converter) 플러그인(Plugin)이 Kotlin으로 첫 발을 내딛는 것을 도와준다. [ Kotlin Koans](https://kotlinlang.org/docs/tutorials/koans.html)는 예제들을 통해 언어의 키 기능들(key features)의 가이드를 제공한다.
 
## 안드로이드 적용사례
Kotlin은 메이저 회사들에 성공적으로 적용됐고, 그 중 몇몇은 그 경험을 공유했다.
* 매월 1억 5천만(150M) 명이 사용하는 Pinterest는 성공적으로 [ Kotlin 적용사례를 소개](https://www.youtube.com/watch?v=mDpnc45WwlI)를 소개했다.
* Basecamp의 안드로이드 앱은 100% Kotlin으로 작성되었고 큰 차이점으로 프로그래머의 만족도와 작업의 질과 속도 향상을 발표했다.
* Keepsafe의 App lock 앱도 100% Kotlin으로 변환되었고, 그로 인해 코드라인이 30% 줄었고, 함수도 10% 줄었다.

## 안드로이드 개발 툴
The Kotlin team offers a set of tools for Android development that goes beyond the standard language features: Kotlin 팀은 안드로이드 기본 기능 이외의 개발툴셋도 제공한다
* [ Kotlin Android Extension](https://kotlinlang.org/docs/tutorials/android-plugin.html) 은 컴파일러 확장(extension) 기능으로 코드에서 findViewById() 호출을 없앨 수 있게 하고 컴파일러가 자동으로 생성한 프로퍼티(synthetic compiler-generated properties)가 그것을 대체한다.
* [ Anko](https://github.com/kotlin/anko)는 Android API들의 Kotlin친화적인 래퍼(wrappers)를 제공한다. 게다가 DSL은 layout.xml을 Kotlin code로 대체할수 있게 한다.

## 다음 단계
* [Android Studio 3.0 Preview](https://developer.android.com/studio/preview/index.html)를 다운 및 설치. Kotlin이 기본적으로 포함되어있다.
* [ Getting Started with Android and Kotlin](https://kotlinlang.org/docs/tutorials/kotlin-android.html) 튜토리얼을 따라서 Kotlin 앱 만들기.
* 더 자세한 내용은, [ reference documentation](https://kotlinlang.org/docs/reference/index.html)과 [ Kotlin Koans](https://kotlinlang.org/docs/tutorials/koans.html)를 확인.
* [ Kotlin for Android Developers](https://leanpub.com/kotlin-for-android-developers) 라는 책은 Kotlin으로 실제 안드·         로이드 앱 개발을 통해 단계적으로 가이드 해준다.
* 구글의 [ sample projects written in Kotlin](https://developer.android.com/samples/index.html?language=kotlin)확인
 
원문: https://kotlinlang.org/docs/reference/android-overview.html
 

