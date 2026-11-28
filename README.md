# gittuf for TerraMaster TOS

验证 NAS 上 Git 仓库的分支签名、变更记录及信任策略。上游开发者为 gittuf contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-gittuf/releases)

```sh
gittuf verify-ref main
```

在启用了 gittuf 策略的 Git 仓库运行。需安装 Git，配置 SSH 签名的流程还需 OpenSSH。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/gittuf/gittuf/releases/tag/v0.18.0) · [对应版本源码](https://github.com/gittuf/gittuf/tree/v0.18.0)
