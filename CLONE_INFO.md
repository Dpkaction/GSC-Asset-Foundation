# GSC Asset Foundation - Clean Clone

## Clone Information
- **Created**: January 16, 2026
- **Publisher**: ztesarbd
- **Source**: GSC-Blockchain-wee20260111T161901Z-3-001\GSC-Blockchain-Custom
- **Clone Location**: GSC-Asset-Foundation-Clone
- **Status**: ✅ CLEANED - Unwanted files removed

## Executable Files Included
- **gscassetfoundation.exe** (36.9 MB) - Main GSC Asset Foundation wallet
- **Publisher**: ztesarbd
- **Product Name**: GSC Asset Foundation
- **Version**: 1.0.0.0

## Complete Codebase Features
- Professional GSC Coin wallet with Bitcoin Core-style interface
- Mining section with difficulty range 5-8 (dropdown selection)
- Send/Receive functionality with Telegram bot integration (@gsc_vags_bot)
- Private key export with security warnings
- Professional supply calculation (shows actual circulating supply)
- Enhanced transaction debugging and validation
- Clean interface (removed corner status elements)
- Fixed double coinbase reward issue
- Comprehensive security features

## Essential Core Files (Cleaned)
- **gsc_wallet_gui.py** - Main GUI application (161 KB)
- **blockchain.py** - Core blockchain implementation (64 KB)
- **wallet_manager.py** - Wallet management (18 KB)
- **network.py** - P2P networking (45 KB)
- **telegram_bot.py** - Telegram integration (6 KB)

## Build Files (Essential Only)
- **build_gscassetfoundation.py** - Build script for executable
- **version_info.txt** - Version metadata with publisher info

## Cleaned Components
- **dist/gscassetfoundation.exe** - ONLY executable (all other .exe files removed)
- **wallets/** - Wallet storage directory
- **mainnet/** - Mainnet deployment files
- **gsc-web/** - Web interface components

## Files Removed During Cleanup
- ❌ All unwanted .exe files (gscvags*.exe)
- ❌ Build artifacts (__pycache__, build/, *.spec)
- ❌ Development files (.git, .venv)
- ❌ Test files (test_*.py, fix_*.py)
- ❌ Duplicate/improved versions (blockchain_improved.py, network_improved.py)
- ❌ Unnecessary build scripts (build_exe.py, build_gsc_exe.py, etc.)

## Usage
1. **Primary**: Run `gscassetfoundation.exe` for the complete wallet application
2. **Development**: Run `python gsc_wallet_gui.py` for development mode
3. All features include Telegram bot integration and professional UI

## Publisher: ztesarbd
## Product: GSC Asset Foundation v1.0.0.0
## Status: Clean, Production-Ready Clone
