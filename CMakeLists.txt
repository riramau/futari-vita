cmake_minimum_required(VERSION 3.16)
include("$ENV{VITASDK}/share/vita.cmake" REQUIRED)
project(futari C)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O2 -std=gnu17 -mthumb -ffixed-r9 -Wall -Wno-unused-function -Wno-misleading-indentation")

add_executable(futari
  src/main.c src/loader.c src/imports.c src/log.c src/debugScreen.c src/objc.c
  src/foundation.c src/collections.c src/uikit.c src/gl.c src/threads.c
  src/files.c src/audio.c src/md5.c src/misc.c src/cg.c src/input.c
  src/archive.c src/font.c src/storekit.c src/convert.c src/mushi.c
  src/pad.c src/overlay.c)
target_link_libraries(futari
  vitaGL vitashark SceShaccCgExt mathneon taihen_stub SceShaccCg_stub
  SceKernelDmacMgr_stub SceGxm_stub SceAppMgr_stub SceCommonDialog_stub
  SceSysmodule_stub stdc++ kubridge_stub SceCtrl_stub SceDisplay_stub
  SceSysmem_stub SceIofilemgr_stub SceAudio_stub SceTouch_stub
  ScePower_stub SceRtc_stub pthread m)

vita_create_self(eboot.bin futari UNSAFE)
vita_create_vpk(MushihimesamaFutari.vpk BUGP00002 eboot.bin VERSION 01.01 NAME "Mushihimesama Futari"
  FILE sce_sys/icon0.png sce_sys/icon0.png
  FILE sce_sys/pic0.png sce_sys/pic0.png
  FILE sce_sys/livearea/contents/bg.png sce_sys/livearea/contents/bg.png
  FILE sce_sys/livearea/contents/startup.png sce_sys/livearea/contents/startup.png
  FILE sce_sys/livearea/contents/template.xml sce_sys/livearea/contents/template.xml
  FILE res/relocs.bin res/relocs.bin
  FILE res/LiberationSans-Bold.ttf res/LiberationSans-Bold.ttf
  FILE res/ipag.ttf res/ipag.ttf
  FILE res/LICENSE-Liberation.txt res/LICENSE-Liberation.txt
  FILE res/LICENSE-IPAfont.txt res/LICENSE-IPAfont.txt
  FILE bezels/bezel1.png bezels/bezel1.png
  FILE bezels/bezel2.png bezels/bezel2.png
  FILE bezels/bezel3.png bezels/bezel3.png
  FILE bezels/bezel4.png bezels/bezel4.png
  FILE bezels/bezel5.png bezels/bezel5.png
  FILE bezels/bezel6.png bezels/bezel6.png
  FILE bezels/bezel7.png bezels/bezel7.png
  FILE bezels/bezel8.png bezels/bezel8.png
  FILE bezels/bezel9.png bezels/bezel9.png
  FILE bezels/bezel10.png bezels/bezel10.png
  FILE bezels/bezel11.png bezels/bezel11.png
  FILE bezels/bezel12.png bezels/bezel12.png
  FILE bezels/bezel13.png bezels/bezel13.png
  FILE bezels/bezel14.png bezels/bezel14.png
  FILE bezels/bezel15.png bezels/bezel15.png
  FILE bezels/bezel16.png bezels/bezel16.png
  FILE bezels/bezel_menu.png bezels/bezel_menu.png
  FILE bezels/bezel_vertical.png bezels/bezel_vertical.png
  FILE bezels/icon_reco_normal.png bezels/icon_reco_normal.png
  FILE bezels/icon_reco_abnormal.png bezels/icon_reco_abnormal.png
  FILE bezels/icon_palm_normal.png bezels/icon_palm_normal.png
  FILE bezels/icon_palm_abnormal.png bezels/icon_palm_abnormal.png)
