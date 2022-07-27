Maps a UTF-16 (wide character) string to a new character string and **set specified CodePage**. The new character string is not necessarily from a multibyte character set.

# Syntax

```
int WINAPI HookMultiByteToWideChar(
	UINT CodePage, 
	DWORD dwFlags,
	LPCSTR lpMultiByteStr,
	int cbMultiByte,
	LPWSTR lpWideCharStr,
	int cchWideChar
)
{
	CodePage = (CodePage >= CP_UTF7) ? CodePage : settings.CodePage;
	return OriginalMultiByteToWideChar(
		CodePage, 
		dwFlags, 
		lpMultiByteStr, 
		cbMultiByte, 
		lpWideCharStr, 
		cchWideChar);
}
```

# Reference

[MultiByteToWideChar function](https://docs.microsoft.com/en-us/windows/win32/api/stringapiset/nf-stringapiset-multibytetowidechar)