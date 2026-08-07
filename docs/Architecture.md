# ENPRIV Architecture

## Layers

Application

↓

User Interface

↓

Browser Controller

↓

Browser Engine

↓

Privacy Engine

↓

Network Engine

↓

Storage Engine

↓

Operating System

---

## Browser Core

BrowserCore

BrowserController

BrowserLifecycle

BrowserSession

WindowManager

TabManager

NavigationManager

HistoryManager

BookmarkManager

DownloadManager

---

## Network

VPNManager

DNSManager

ProxyManager

NetworkMonitor

ConnectionManager

RoutingEngine

---

## Privacy

CookieIsolation

FingerprintProtection

TrackerBlocker

IdentityManager

SessionIsolation

TemporaryProfiles

---

## Storage

DatabaseManager

CacheManager

HistoryDatabase

BookmarkDatabase

DownloadDatabase

SessionDatabase

---

## Security

PermissionManager

SandboxManager

CertificateManager

EncryptionManager

AuditManager

---

## AI

AIManager

ProviderManager

ConversationManager

PromptEngine

ModelManager

---

## UI

TitleBar

Sidebar

AddressBar

Tabs

WebRenderer

StatusBar

Settings

Downloads

Bookmarks

History

Workspaces

DeveloperTools

---

## Plugins

PluginManager

PluginAPI

PluginLoader

PluginSandbox

---

Everything communicates through interfaces.

No module directly depends on implementation.