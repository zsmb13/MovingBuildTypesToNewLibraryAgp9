### Moving build types to a separate Android library with AGP9 sample

A very quick and basic sample showcasing how to create an `IS_DEBUG` constant with BuildConfig that has different values based on the current Android build type.

As described [in the docs](https://developer.android.com/kotlin/multiplatform/plugin#unsupported-features-and-workarounds):

> If you require build variants, our recommendation is to create a separate standalone Android library module using the com.android.library plugin, configure build types and product flavors within that module, and then consume it as a standard project dependency from your Kotlin Multiplatform library's androidMain source set.
