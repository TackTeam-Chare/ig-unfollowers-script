# IG Unfollowers Checker

สคริปต์สำหรับหาบัญชีบน Instagram ที่ "เราติดตามเขา แต่เขาไม่ได้ติดตามเรากลับ" 

## 🛡 ความปลอดภัย & ข้อดี
- **ปลอดภัย 100%:** ไม่มีการขอรหัสผ่าน ไม่ต้องล็อกอินผ่านแอป Third-party 
- **Privacy:** โค้ดทำงานแบบ Local บนเบราว์เซอร์ของคุณเท่านั้น ไม่มีการส่งข้อมูลออกไปยังเซิร์ฟเวอร์อื่น
- **อัปเดตง่าย:** ดึงข้อมูลจากโครงสร้างหน้าเว็บ (DOM) โดยตรง ไม่พึ่งพา API ที่มักจะถูกจำกัดสิทธิ์โดย Instagram

---

## 🛠 วิธีใช้งาน

ใช้งานผ่านเบราว์เซอร์บนคอมพิวเตอร์ (Chrome / Edge / Safari)

### 1. โหลด Script
ไปที่หน้าโปรไฟล์ Instagram ของคุณ กด `F12` (หรือคลิกขวา > Inspect) เพื่อเปิด Developer Tools แล้วไปที่แท็บ **Console** จากนั้นก๊อปปี้โค้ดนี้ไปวางแล้วกด `Enter` 

```javascript
function getProfileCounts() {
    const parseCount = (text) => {
        const clean = (text || '').replace(/,/g, '').trim();
        const m = clean.match(/^(\d+(?:\.\d+)?)([KMB])?$/i);
        if (!m) return null;
        const n = parseFloat(m[1]);
        const unit = (m[2] || '').toUpperCase();
        const mult = unit === 'K' ? 1e3 : unit === 'M' ? 1e6 : unit === 'B' ? 1e9 : 1;
        return Math.round(n * mult);
    };

    const counts = { followers: null, following: null };
    const links = document.querySelectorAll('a[role="link"]');
    for (const a of links) {
        const text = (a.innerText || a.textContent || '').toLowerCase();
        const titleEl = a.querySelector('span[title]');
        const numText = titleEl?.getAttribute('title') || a.querySelector('span span')?.textContent || '';
        const val = parseCount(numText);
        if (val === null) continue;

        if (text.includes('follower') || text.includes('ผู้ติดตาม')) counts.followers = val;
        if (text.includes('following') || text.includes('กำลังติดตาม')) counts.following = val;
    }
    return counts;
}

async function autoScrollAndCollect(expectedCount = null) {
    // IG อาจทิ้ง <div role="dialog"> เก่าที่ปิดแล้วไว้ใน DOM ต้องเลือกอันที่เปิดแสดงอยู่จริงและอยู่บนสุด
    const visibleDialogs = Array.from(document.querySelectorAll('div[role="dialog"]')).filter(d => {
        const rect = d.getBoundingClientRect();
        const style = window.getComputedStyle(d);
        return rect.width > 0 && rect.height > 0 && style.display !== 'none' && style.visibility !== 'hidden';
    });
    const dialog = visibleDialogs[visibleDialogs.length - 1];
    if (!dialog) {
        console.error('❌ ไม่พบหน้าต่างรายชื่อที่เปิดอยู่ กรุณาคลิกเปิดหน้าต่าง Followers หรือ Following ก่อนรัน');
        return [];
    }

    // ดึงยอดเป้าหมายจาก aria-label ของ dialog ที่เปิดอยู่จริง + ตัวเลขหน้าโปรไฟล์
    if (expectedCount === null) {
        const counts = getProfileCounts();
        const label = (dialog.getAttribute('aria-label') || dialog.querySelector('h2')?.textContent || '').toLowerCase();
        if (label.includes('follower') || label.includes('ผู้ติดตาม')) expectedCount = counts.followers;
        else if (label.includes('following') || label.includes('กำลังติดตาม')) expectedCount = counts.following;
    }

    const IGNORED = new Set(['explore', 'accounts', 'direct', 'reels', 'stories', 'p', 'reel', 'tv']);
    const VALID_ACTIONS = new Set(['remove', 'following', 'follow', 'requested', 'ลบ', 'กำลังติดตาม', 'ติดตาม', 'ส่งคำขอแล้ว']);
    const collected = new Set();

    // เก็บเฉพาะแถวบัญชีจริง (ต้องมีปุ่ม Remove/Following/Follow และหยุดก่อนหัวข้อ Suggested)
    const collectVisible = () => {
        const listWrapper = scrollContainer.querySelector('div[style*="flex-direction: column"]') || scrollContainer;
        const rows = listWrapper.children;
        for (const row of rows) {
            const rowText = (row.innerText || '').toLowerCase();
            if (rowText.includes('suggested for you') || rowText.includes('แนะนำสำหรับคุณ')) break;

            const actionBtn = row.querySelector('button, [role="button"][tabindex="0"]:not([aria-disabled="true"])');
            const btnText = (actionBtn?.innerText || actionBtn?.textContent || '').trim().toLowerCase();
            if (btnText && !VALID_ACTIONS.has(btnText)) continue;

            const link = row.querySelector('a[role="link"][href^="/"]');
            if (!link) continue;
            const path = (link.getAttribute('href') || '').split('?')[0];
            const m = path.match(/^\/([A-Za-z0-9._]{1,30})\/?$/);
            if (!m) continue;
            const username = m[1];
            if (!IGNORED.has(username.toLowerCase())) collected.add(username);
        }
    };

    // หา scroll container ที่เลื่อนได้จริง (ทดสอบขยับ scrollTop ด้วย กันพลาดไปจับกล่อง height: auto)
    let scrollContainer = null;
    const firstLink = dialog.querySelector('a[role="link"][href^="/"]');
    if (firstLink) {
        let el = firstLink.parentElement;
        while (el && el !== dialog) {
            const style = window.getComputedStyle(el);
            if (el.scrollHeight > el.clientHeight + 5 && ['auto', 'scroll', 'overlay'].includes(style.overflowY)) {
                const prev = el.scrollTop;
                el.scrollTop = prev + 1;
                if (el.scrollTop !== prev || el.scrollHeight > el.clientHeight + 20) {
                    el.scrollTop = prev;
                    scrollContainer = el;
                    break;
                }
            }
            el = el.parentElement;
        }
    }

    if (!scrollContainer) {
        console.error('❌ หาพื้นที่เลื่อนไม่เจอ ลองเลื่อนหน้าต่างขึ้นลง 1 ครั้งแล้วรันใหม่');
        return [];
    }

    const isLoading = () => Boolean(
        dialog.querySelector('[role="progressbar"], svg[aria-label*="Loading"], svg[aria-label*="กำลังโหลด"]')
    );
    const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

    const dialogTitle = dialog.getAttribute('aria-label') || 'List';
    console.log(`⏳ [${dialogTitle}] เริ่มเก็บรายชื่อ${expectedCount ? ` (เป้าหมาย ~${expectedCount} บัญชี)` : ''}... ห้ามปิดหน้าต่าง`);
    scrollContainer.scrollTop = 0;
    await sleep(300);
    collectVisible();

    let staleRounds = 0;
    const maxStaleRounds = 6;
    let lastLogged = 0;

    while (true) {
        const beforeSize = collected.size;
        const prevScrollHeight = scrollContainer.scrollHeight;
        const step = Math.max(250, Math.floor(scrollContainer.clientHeight * 0.75));
        const atBottom = scrollContainer.scrollTop + scrollContainer.clientHeight >= scrollContainer.scrollHeight - 10;

        // เลื่อนทีละช่วง (75% ของหน้าจอ) เพื่อไม่ให้ Virtualized List ข้ามแถวตรงกลาง
        if (!atBottom) {
            scrollContainer.scrollTop = Math.min(scrollContainer.scrollHeight, scrollContainer.scrollTop + step);
            await sleep(280);
            collectVisible();
        } else {
            // ถึงก้นกล่องแล้ว รอ API โหลดหน้าถัดไป
            scrollContainer.scrollTop = scrollContainer.scrollHeight;
            await sleep(600);
            collectVisible();

            let waitLoops = 0;
            while (isLoading() && waitLoops < 20) {
                await sleep(350);
                collectVisible();
                if (scrollContainer.scrollHeight > prevScrollHeight) break;
                waitLoops++;
            }
        }

        const progressed = collected.size > beforeSize || scrollContainer.scrollHeight > prevScrollHeight || !atBottom;
        if (collected.size - lastLogged >= 50) {
            lastLogged = collected.size;
            console.log(`📥 [${dialogTitle}] เก็บแล้ว ${collected.size}${expectedCount ? ` / ~${expectedCount}` : ''} บัญชี`);
        }

        if (progressed) {
            staleRounds = 0;
        } else {
            staleRounds++;
            // ขยับขึ้นแล้วเลื่อนลงใหม่เพื่อปลุก IntersectionObserver ของ IG
            scrollContainer.scrollTop = Math.max(0, scrollContainer.scrollTop - 300);
            await sleep(250);
            scrollContainer.scrollTop = scrollContainer.scrollHeight;
            await sleep(700 + staleRounds * 300);
            collectVisible();

            if (collected.size > beforeSize || scrollContainer.scrollHeight > prevScrollHeight) {
                staleRounds = 0;
                continue;
            }
            if (staleRounds >= maxStaleRounds) break;
        }
    }

    const result = Array.from(collected);
    if (expectedCount && result.length < expectedCount) {
        console.warn(`⚠️ [${dialogTitle}] เก็บได้ ${result.length}/${expectedCount} บัญชี (ส่วนต่างมักเกิดจากบัญชีที่ถูกปิดชั่วคราว/ระงับ ซึ่ง IG ซ่อนจากรายชื่อ)`);
    } else {
        console.log(`✅ [${dialogTitle}] เก็บรายชื่อครบ: ${result.length} บัญชี`);
    }
    return result;
}
```

### 2. ดึงข้อมูล "กำลังติดตาม" (Following)

คลิกเปิดหน้าต่าง **กำลังติดตาม (Following)** บนหน้า IG ของคุณ จากนั้นวางคำสั่งนี้ใน Console แล้วกด `Enter` (รอจนกว่าระบบจะเก็บข้อมูลเสร็จ)

```javascript
window.myFollowing = await autoScrollAndCollect();

```

### 3. ดึงข้อมูล "ผู้ติดตาม" (Followers)

ปิดหน้าต่างเดิม แล้วคลิกเปิดหน้าต่าง **ผู้ติดตาม (Followers)** จากนั้นวางคำสั่งนี้ใน Console แล้วกด `Enter` (รอจนกว่าระบบจะเก็บข้อมูลเสร็จ)

```javascript
window.myFollowers = await autoScrollAndCollect();

```

### 4. เช็คคนไม่ฟอลกลับ & ส่งออกไฟล์ `.txt`

เมื่อได้ข้อมูลครบทั้ง 2 ส่วน ให้รันคำสั่งสุดท้ายนี้เพื่อเปรียบเทียบรายชื่อ พร้อมดาวน์โหลดไฟล์ `unfollowers.txt` เก็บไว้ดูในเครื่อง:

```javascript
const followersSet = new Set(window.myFollowers);
const unfollowers = window.myFollowing.filter(user => !followersSet.has(user));
console.log(`🔍 พบคนไม่ฟอลกลับ: ${unfollowers.length} บัญชี`);
console.table(unfollowers);

// สั่งดาวน์โหลดเป็นไฟล์ .txt
const blob = new Blob([unfollowers.join('\n')], { type: 'text/plain' });
const link = document.createElement('a');
link.href = URL.createObjectURL(blob);
link.download = 'unfollowers.txt';
link.click();
```

---

## 📌 ข้อควรระวัง

เมื่อได้รายชื่อแล้ว แนะนำให้ค้นหาและกด Unfollow ด้วยตัวเองทีละคน **อย่ากดรัวๆ หรือใช้บอทกด Unfollow อัตโนมัติ** เพราะอาจทำให้บัญชีของคุณโดนบล็อกการกระทำ (Action Block) จากระบบป้องกันสแปมของ Instagram ได้
