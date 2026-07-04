### ကွန့်ခြင်းကဏ္ဍ

ကျွမ်းကျင်လှတယ်တော့ မဟုတ်၊ အေအိုင်အေးဂျင့်ရယ်လို့ နာမည်တွေ လွတ်ကြီးနေလို့ နောက်ကွယ်မှာ ဘာလိုတွေ အလုပ်လုပ်လဲဆိုတာ စိတ်ဝင်စားမိသား။ 

အဲ‌တော့ ဘယ်ကစမလဲ ပေါ့။ 

ပိုင်သုန် (Python) က မတောက်တခေါက်တတ်ထားတော့ ပိုင်သုန်က စမလား။ Langchain, Langgraph, Langsmith, Llamaindex, Crewai မျိုးတွေစုံလို့ ရှယ်ကို ပြည့်စုံတဲ့ အသင့်သုံးစရာတွေ အများကြီးပဲ။ နောက်ကွယ်က အသေးစိပ် သဘောတရားတွေကိုလည်း ပိုင်သုန်နဲ့ ရေးလို့ရသေးဗျာ, tutorial တွေ စုံလို့။ ဆို‌တော့ နည်းနည်း ပျင်းစရာကြီး။ 

ချဲလန့်ဂျင်းဖြစ်တာလေး လုပ်ကြည့်ချင်လို့ သံကြေးတက် (Rust) နဲ့ စမ်းကြည့်မယ်ဗျာ။ 

သံကြေးတက်က ပိုင်သုန်ထက် ဘာတွေသာလို့လဲ မေးရင် ဘာမှ မသာသေးပါဘူး။ သေချာလည်း ကျွန်တော် မသိပါဘူး။ ပိုမြန်တယ်လို့တော့ ပြောကြတာပဲ၊ ၁စက္ကန့်ရဲ့ အပုံ ၁၀၀ ပုံ ၁ ပုံလောက်ပေါ့။ သံကြေးတက်ကမှ အလုပ်‌တောင် ပိုရှုပ်သေး။ 

လွယ်နေတာကို ခက်အောင်လုပ်တဲ့ အရူးလို့ပဲ ပြောပါ‌တော့ ... 

---

### လိုတာလေးများ 

၁။ ကုတ်ရေးမယ့် ကုတ်အယ်ဒီတာ တစ်ခုခု (VS code, Cursor, Zed, Vim, JetBrain, ...) တစ်ခုဆိုရပါပြီ။ 

၂။ ဝင်းဒိုး(window) ၊ လင်းနစ်(linux) ၊ မက်(mac) ၊ အန်းဒရိုက် (android) ကြိုက်တာသာသုံး

၃။ rustc (သံကြေးတက်အတွက်)၊ နဲ့ cargo (သံကြေးတက်ကို စီမံခန့်ခွဲဖို့) နှစ်ခုကို အင်စတော (install) ဖို့ အောက်ကအတိုင်းပဲဗျို့။ 

#### Window: 

မူရင်း: [https://rust-lang.org/tools/install/](https://rust-lang.org/tools/install/)
ဒါမှမဟုတ် ဒီအောက်ကနေ အလွယ်ယူလည်းရတယ်။ မူရင်းကသွား ဒေါင်းရင် ပိုကောင်းတာပေါ့။ ကိုယ့်စက်နဲ့ ကိုက်မယ့် တစ်ခုခုကို ဒေါင်းပြီး install ရုံပဲ။ 

32-bit: [https://static.rust-lang.org/rustup/dist/i686-pc-windows-msvc/rustup-init.exe](https://static.rust-lang.org/rustup/dist/i686-pc-windows-msvc/rustup-init.exe)

x64: [https://static.rust-lang.org/rustup/dist/x86_64-pc-windows-msvc/rustup-init.exe](https://static.rust-lang.org/rustup/dist/x86_64-pc-windows-msvc/rustup-init.exe)

arm64: [https://static.rust-lang.org/rustup/dist/aarch64-pc-windows-msvc/rustup-init.exe](https://static.rust-lang.org/rustup/dist/aarch64-pc-windows-msvc/rustup-init.exe)

#### Linux/ Mac/ Termux (android): 

terminal ကိုသွား၊ အောက်က စာကြောင်းကို run ပြီး သူမေးတာကို အဖြေရွေးရုံပဲ။ 
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
---

### Install ပြီးရင်
Window: 
1. powrshell ကိုဖွင့် (Win + R > powershell > Enter [or] start > powershell) 
2. `rustc --version` ရေးပြီး Enter ခေါက်၊ Error မတက် `rustc x.xx.xx` ဆိုရင် Ok
3. `cargo --version` ရေးပြီး Enter ခေါက်၊ Error မတက် `cargo x.xx.xx` ဆိုရင် Ok

Linux/ Mac/ Termux: 
1. terminal အသစ်ဖွင့်
2. `rustc --version` ရေးပြီး Enter ခေါက်၊ Error မတက် `rustc x.xx.xx` ဆိုရင် Ok
3. `cargo --version` ရေးပြီး Enter ခေါက်၊ Error မတက် `cargo x.xx.xx` ဆိုရင် Ok

ဒါဆို စ'ကုတ်လို့ရပြီ။ p.s. ယားလို့ကုတ်တာမဟုတ်။ 


