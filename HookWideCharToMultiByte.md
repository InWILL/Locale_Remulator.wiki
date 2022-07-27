Maps a UTF-16 (wide character) string to a new character string and **set specified CodePage**. The new character string is not necessarily from a multibyte character set.

# Syntax
```
int WINAPI HookWideCharToMultiByte(
	UINT CodePage, 
	DWORD dwFlags,
	LPCWSTR lpWideCharStr, 
	int cchWideChar, 
	LPSTR lpMultiByteStr, 
	int cbMultiByte, 
	LPCSTR lpDefaultChar, 
	LPBOOL lpUsedDefaultChar)
{
	CodePage = (CodePage >= CP_UTF7) ? CodePage : settings.CodePage;
	return OriginalWideCharToMultiByte(
		CodePage, 
		dwFlags, 
		lpWideCharStr, 
		cchWideChar, 
		lpMultiByteStr, 
		cbMultiByte, 
		lpDefaultChar, 
		lpUsedDefaultChar
	);
}
```

#Reference

[WideCharToMultiByte function](https://docs.microsoft.com/en-us/windows/win32/api/stringapiset/nf-stringapiset-widechartomultibyte)