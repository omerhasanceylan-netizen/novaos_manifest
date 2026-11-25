A="api"; G="github"; C="com"
URL=$(curl -sL "https://$A.$G.$C/repos/MisterZtr/LineageOS_gsi/releases" | grep -o "https://[^\"']*arm64_bgN[^\"']*\.xz" | head -n 1)
echo "Bulunan: $URL"
aria2c -x 16 -s 16 -o novaos_base.img.xz "$URL"
H="https://github.com"
R="MisterZtr/LineageOS_gsi/releases/latest"
URL=$(curl -s "$H/$R" | grep "browser_download_url" | grep "arm64_bgN" | cut -d '"' -f 4 | head -n 1)
echo "$URL"
aria2c -x 16 -s 16 -o novaos_base.img.xz "$URL"
URL=$(curl -s https://github.com | grep "browser_download_url" | grep "arm64_bgN" | cut -d '"' -f 4 | head -n 1)
echo "$URL"
aria2c -x 16 -s 16 -o novaos_base.img.xz "$URL"
cd ~/novaos_rom
resize2fs novaos_base.img 5G
debugfs -R "cat /system/build.prop" novaos_base.img > build.prop
sed -i 's/LineageOS/NovaOS/g; s/lineage/novaos/g' build.prop
echo "ro.telephony.default_network=26" >> build.prop
echo "ro.novaos.version=1.0-5G" >> build.prop
echo "ro.novaos.codename=Potato Fries" >> build.prop
echo "ro.build.display.id=NovaOS 1.0 (Potato Fries) 5G" >> build.prop

{
  echo "rm /system/media/bootanimation.zip"
  echo "write /sdcard/novaos/bootanimation.zip /system/media/bootanimation.zip"
  [ -f /sdcard/novaos/Apps7.apk ] && echo "mkdir /system/priv-app/Apps7" && echo "write /sdcard/novaos/Apps7.apk /system/priv-app/Apps7/Apps7.apk"
  [ -f /sdcard/novaos/MapFind.apk ] && echo "mkdir /system/app/MapFind" && echo "write /sdcard/novaos/MapFind.apk /system/app/MapFind/MapFind.apk"
  [ -f /sdcard/novaos/Settings.apk ] && echo "mkdir /system/priv-app/NovaSettings" && echo "write /sdcard/novaos/Settings.apk /system/priv-app/NovaSettings/NovaSettings.apk"
  [ -f /sdcard/novaos/Gemida.apk ] && echo "mkdir /system/priv-app/Gemida" && echo "write /sdcard/novaos/Gemida.apk /system/priv-app/Gemida/Gemida.apk"
  echo "rm /system/build.prop"
  echo "write build.prop /system/build.prop"
} | debugfs -w novaos_base.img

mv novaos_base.img "/sdcard/novaos/NovaOS-1.0-PotatoFries-5G.img"
truncate -s 3G novaos_base.img
e2fsck -fy novaos_base.img
cd ~/novaos_rom
[ -f /sdcard/novaos/NovaOS-1.0-PotatoFries-5G.img ] && mv /sdcard/novaos/NovaOS-1.0-PotatoFries-5G.img novaos_base.img
ls -lh novaos_base.img
