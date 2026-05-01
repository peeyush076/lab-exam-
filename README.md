# lab-exam-
const urls = [
  "https://example.com/b",
  "https://example.com/a",
  "https://google.com",
];

urls.sort(); // default lexicographic sort

console.log(urls);
const urls = [
  "https://example.com/b",
  "https://example.com/a",
  "https://google.com",
];

urls.sort((a, b) => {
  const urlA = new URL(a);
  const urlB = new URL(b);

  // Compare hostname first
  if (urlA.hostname !== urlB.hostname) {
    return urlA.hostname.localeCompare(urlB.hostname);
  }

  // Then compare pathname
  return urlA.pathname.localeCompare(urlB.pathname);
});

console.log(urls);
function sortQueryParams(url) {
  const u = new URL(url);

  const params = [...u.searchParams.entries()]
    .sort(([keyA], [keyB]) => keyA.localeCompare(keyB));

  u.search = new URLSearchParams(params).toString();

  return u.toString();
}

const url = "https://example.com?b=2&a=1&c=3";
console.log(sortQueryParams(url));
urls.sort((a, b) => {
  const aVal = new URL(a).searchParams.get("id") || "";
  const bVal = new URL(b).searchParams.get("id") || "";

  return aVal.localeCompare(bVal);
});
urls.sort((a, b) => a.toLowerCase().localeCompare(b.toLowerCase()));
