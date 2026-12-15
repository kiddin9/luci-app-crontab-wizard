#
# Copyright 2025-2026 Rafał Wabik - IceG - From eko.one.pl forum
#
# MIT License
#

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-crontab-wizard
LUCI_TITLE:=Visual Scheduled Tasks (Crontab) replacement for LuCI JS
MAINTAINER:=Rafał Wabik <4Rafal@gmail.com>
LUCI_DESCRIPTION:=Visual scheduled tasks manager with keyless AI & natural language generator replacing stock system/crontab.
LUCI_DEPENDS:=+luci-mod-system
PKG_VERSION:=1.6.0
PKG_RELEASE:=1
LUCI_PKGARCH:=all

define Package/$(PKG_NAME)/conffiles
/etc/config/crontab_wizard
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
