# Android build tools

LikeCodex invokes separate build tools using command-line arguments and files. The tools retain their respective licenses. This distribution does not restrict rights granted by those licenses.

* Android Asset Packaging Tool 2, AOSP. Separate unmodified binaries from ReVanced/aapt2 v1.1.0. Source, pinned submodules and build scripts are available at https://github.com/ReVanced/aapt2/tree/v1.1.0 . Clone that tag recursively for the full build tree. See AAPT2-build-GPL-3.0.txt and Codex-APACHE-2.0.txt.
* AOSP Android 35 public API stubs and resources from https://android.googlesource.com/platform/prebuilts/sdk/+/refs/heads/main/35/public/ . See Android-API35-libcore.txt and Apache License 2.0.
* Eclipse Compiler for Java 4.6.1, Eclipse Foundation contributors. EPL 1.0, see ECJ-about.txt and ECJ-EPL-1.0.txt. Source distribution at https://repo.maven.apache.org/maven2/org/eclipse/jdt/core/compiler/ecj/4.6.1/ecj-4.6.1-sources.jar . The compiler is converted to DEX for Android.
* Android dx 14.0.0_r21, Android Open Source Project and Jake Wharton. Apache License 2.0. Source at https://github.com/JakeWharton/dalvik-dx .
