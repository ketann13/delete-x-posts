# DeleteX

A simple browser console script to bulk-delete all your posts on X (formerly Twitter).

## How It Works

The script runs in your browser's developer console and automatically:

1. Finds the **"More" (⋯)** button on each post
2. Clicks **Delete** from the dropdown menu
3. Confirms the deletion
4. Scrolls down to load more posts and repeats

## Usage

1. Go to your **X profile page** → **Posts** tab  
2. Open **Developer Tools** (`F12` or `Ctrl + Shift + I`)  
3. Go to the **Console** tab  
4. Paste the script below and press **Enter**

```js
async function deleteTweets() {
  const sleep = (ms) => new Promise(r => setTimeout(r, ms));

  while (true) {
    let moreButtons = [...document.querySelectorAll('[aria-label="More"]')];

    if (moreButtons.length === 0) {
      window.scrollTo(0, document.body.scrollHeight);
      await sleep(3000);
      continue;
    }

    moreButtons[0].click();
    await sleep(1000);

    let deleteBtn = [...document.querySelectorAll('span')]
      .find(el => el.innerText === 'Delete');

    if (deleteBtn) {
      deleteBtn.click();
      await sleep(1000);

      let confirmBtn = [...document.querySelectorAll('span')]
        .find(el => el.innerText === 'Delete');

      if (confirmBtn) confirmBtn.click();
    }

    await sleep(3000);
  }
}

deleteTweets();
```

## Stopping the Script

To stop execution, either:

- **Close the browser tab**, or  
- Press `Ctrl + C` in the console, or  
- Refresh the page

## ⚠️ Disclaimer

- **This action is irreversible.** Deleted posts cannot be recovered.
- Use at your own risk. This is not affiliated with or endorsed by X.
- X may rate-limit or temporarily restrict your account during bulk deletion.
