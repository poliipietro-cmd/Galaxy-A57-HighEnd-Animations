# Samsung Galaxy A57 5G — High-End Animations (One UI 9)

A lightweight, systemless **Magisk / KernelSU / APatch** module (also compatible with **Temp Root**) that enables Galaxy S-series flagship launcher and system animations (`HighEnd`) on the **Samsung Galaxy A57 5G** running **One UI 9 (Android 17)**.

---

## ✨ Features
- **Flagship High-End Animations**: Enables smooth, elastic app opening/closing and gesture navigation curves (`SEC_FLOATING_FEATURE_LAUNCHER_CONFIG_ANIMATION_TYPE=HighEnd`).
- **Stock Blur Preserved**: Keeps the original Samsung blur intact without forcing heavy live-blur parameters on the Exynos GPU, preventing frame drops and UI lag.
- **Safe & Anti-Crash**: Automatically validates `floating_feature.xml` integrity before mounting to prevent `SystemUI` or `SSRM` crashes.

---

## 📥 Option 1: Quick Install (Pre-built ZIP)
1. Go to the **[Releases](../../releases)** section and download **`A57_Safe_HighEnd_v3.0.zip`**.
2. Open **Magisk** (or **KernelSU** / **APatch**) -> go to **Modules** -> tap **Install from storage**.
3. Select **`A57_Safe_HighEnd_v3.0.zip`** and reboot your phone (or perform a **Soft Reboot** if using Temp Root).
4. *(Tip)* Wait 20–30 seconds after boot for One UI Home to rebuild its shader cache so animations become completely smooth.

---

## 🛠️ Option 2: How to Build the Module Yourself (Termux / Linux)
If you want to inspect the code or build the flashable `.zip` directly on your device using **Termux**:

1. Install required packages (`curl` and `zip`):
   ```bash
   pkg update && pkg install curl zip -y
   ```
2. Run the automated build script:
   ```bash
   cat << 'EOF' > build_a57_highend.sh
   #!/bin/bash
   MOD_ID="a57_safe_highend"
   ZIP_NAME="A57_Safe_HighEnd_v3.0.zip"
   rm -rf "\(MOD_ID" "\)ZIP_NAME"
   mkdir -p "\$MOD_ID/META-INF/com/google/android"

   cat << 'EOP' > "\$MOD_ID/module.prop"
   id=a57_safe_highend
   name=Galaxy A57 Safe High-End Animations
   version=v3.0
   versionCode=3
   author=poliipietro-cmd
   description=Safe High-End animations for Samsung Galaxy A57 5G (One UI 9) with automatic XML validation.
   EOP

   cat << 'EOP' > "\$MOD_ID/post-fs-data.sh"
   #!/system/bin/sh
   MODDIR=\${0%/*}
   ORIG_FILE=""
   for path in /system/etc/floating_feature.xml /vendor/etc/floating_feature.xml; do
       [ -f "\(path" ] && ORIG_FILE="\)path" && break
   done

   if [ -n "\$ORIG_FILE" ]; then
       TARGET_FILE="MODDIRORIG_FILE"
       mkdir -p "(dirname "TARGET_FILE")"
       cp -f "\(ORIG_FILE" "\)TARGET_FILE"

       if grep -q "SEC_FLOATING_FEATURE_LAUNCHER_CONFIG_ANIMATION_TYPE" "\$TARGET_FILE"; then
           sed -i 's|<SEC_FLOATING_FEATURE_LAUNCHER_CONFIG_ANIMATION_TYPE>.*</SEC_FLOATING_FEATURE_LAUNCHER_CONFIG_ANIMATION_TYPE>|<SEC_FLOATING_FEATURE_LAUNCHER_CONFIG_ANIMATION_TYPE>HighEnd</SEC_FLOATING_FEATURE_LAUNCHER_CONFIG_ANIMATION_TYPE>|g' "\$TARGET_FILE"
       else
           sed -i 's|</SecFloatingFeatureSet>|  <SEC_FLOATING_FEATURE_LAUNCHER_CONFIG_ANIMATION_TYPE>HighEnd</SEC_FLOATING_FEATURE_LAUNCHER_CONFIG_ANIMATION_TYPE>\n</SecFloatingFeatureSet>|g' "\$TARGET_FILE"
       fi

       if ! grep -q "</SecFloatingFeatureSet>" "\$TARGET_FILE"; then
           rm -f "\$TARGET_FILE"
       fi
   fi
   EOP
   chmod 755 "\$MOD_ID/post-fs-data.sh"

   printf "#MAGISK\n" > "\$MOD_ID/META-INF/com/google/android/updater-script"
   curl -sL "https://githubusercontent.com" -o "\$MOD_ID/META-INF/com/google/android/update-binary"
   cd "\$MOD_ID" && zip -qr "../\(ZIP_NAME" . && cd .. && rm -rf "\)MOD_ID"
   echo "[OK] Built: \$ZIP_NAME"
   EOF
   bash build_a57_highend.sh
   ```

---

## ⚠️ Compatibility & Disclaimer
- Tested on **Samsung Galaxy A57 5G** running **One UI 9 (Android 17)**.
- Requires root access (or Temp Root). Flash at your own risk.
