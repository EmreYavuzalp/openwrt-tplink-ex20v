# SPDX-License-Identifier: GPL-3.0-or-later
# Copyright (C) 2026 Emre Yavuzalp

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-emergency-intercom
PKG_VERSION:=1.0.0
PKG_RELEASE:=1

PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=Emre Yavuzalp <emreyavuzalp2@gmail.com>

LUCI_TITLE:=LuCI Support for Offline Emergency SIP Intercom
LUCI_DESCRIPTION:=Standalone offline local SIP intercom (Asterisk PJSIP) for emergency and home/building communication without internet or GSM networks.
LUCI_DEPENDS:=+luci-base +asterisk +asterisk-pjsip +asterisk-bridge-simple +asterisk-codec-alaw +asterisk-codec-ulaw +asterisk-res-rtp-asterisk +asterisk-res-clioriginate
LUCI_PKGARCH:=all

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
