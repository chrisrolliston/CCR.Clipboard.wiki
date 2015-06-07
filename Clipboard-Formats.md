Any clipboard interface needs a way to identify individual clipboard formats. For the stock VCL TClipboard, formats are identified using the CF_XXX values of the Windows API directly. The CCR.Clipboard unit, in contrast, defines its own opaque type for the purpose (TClipboardFormat), declaring instances of it for common formats available on both Windows and Apple platfoms (cfUnicodeText, cfPNG, etc.).

Nevertheless, internally a TClipboardFormat is really nothing but a CF_XXX value on Windows; on Apple platforms, in contrast, it is a casted CFStringRef, i.e. the native way to identify a clipboard format on OS X and iOS. Normally the internal representation shouldn't need consideration however.

TClipboardFormat
----------------

TClipboardFormat is implemented as a record type with Name, Description, ConformsTo and ToHexString members; instances can be compared for equality (= or <>), but not greater than or lesser than relations (< or > etc.):

`Name` will be the format name registered with the OS for a 'custom' format on on Windows, otherwise an appropriate hard coded value on that platform. On iOS and OS X it will be either a legacy pasteboard type identifier or a modern UTI as applicable (e.g. 'public.png' for cfPNG). The standard TClipboardFormat instances prefer UTI representations by design.

`Description` will default to the system-registered format description on Apple platforms, the format name otherwise. On my Mac the following holds good:

	cfFileName.Description = 'file URL'
	cfGIF.Description = 'Graphics Interchange Format (GIF)'
	cfJPEG.Description = 'JPEG image'
	cfPNG.Description = 'Portable Network Graphics image'
	cfRTF.Description = 'rich text (RTF)'
	cfTIFF.Description = 'TIFF image'
	cfUnicodeText.Description = 'text'
	cfURL.Description = 'URL'
	cfUTF8Text.Description = 'text'

Within your own application to you can customise a format's description by calling TClipboard.RegisterFormatDescription:

	ShowMessage(cfPNG.Description); //show default
	TClipboard.RegisterFormatDescription(cfPNG, 'PNG Image - Best');
	ShowMessage(cfPNG.Description); //'PNG Image - Best'

	ShowMessage(cfPNG.Name);

  It is fine to call RegisterFormatDescription multiple times for the same format - the old values will just get replaced.

`ConformsTo` on iOS and OS X tests for whether the format is either the same format as the operand or a specialisation of it. Essentially it's a test for compatibility - internally it maps to the UTITypeConformsTo API function, normalising non-UTI formats to their UTI equivalent first if necessary on OS X. On Windows ConformsTo is just a test for equality.

`ToHexString` is a simple wrapper round IntToHex that is passed the raw ordinal value of the format. On Apple platforms this value will be meaningless given the raw ordinal value will be a casted pointer, and in principle the same format might be found multiple times in memory with different addresses.

Internal Format Representations
-------------------------------

If you really want to get to the native representation of a clipboard format you can by using either CCR.Clipboard.Apple or CCR.Clipboard.Win as appropriate. Doing so will add a Handle instance property and a Wrap class function to TClipboardFormat, which convert to and from a native representation respectively. In the case of OS X or iOS, CCR.Clipboard.Apple will also provide TClipboardFormat with IsUTI and ToNSString methods:

	uses MacApi.CoreFoundation, CCR.Clipboard.Apple;
	
	procedure WorkWithPasteboardType(TypeName: CFStringRef);
	var
	  ClipFormat: TClipboardFormat;
	begin
	  ClipFormat := TClipboardFormat.Wrap(TypeName);
	  if ClipFormat.IsUTI then //...

Formats vs. types
-----------------

As you would expect, TClipboard has a HasFormat property for testing whether a given format is currently available:

	if Clipboard.HasFormat(cfPNG) then //...

This is also overload to take an array of formats and return the first one matched (if any):

	var
	  Matched: TClipboardFormat;
	begin
	  if Clipboard.HasFormat([cfPNG, cfTIFF], Matched) then //...

However, in general you should think less about whether a specific format is on the clipboard than whether a given type can be read from it:

	if Clipboard.HasText then //...
	if Clipboard.HasFile then //...
	if Clipboard.HasURL then //...
	if Clipboard.HasVirtualFile then //...
	if Clipboard.HasFormatFor(TBitmap) then //...
	if Clipboard.HasFormatFor<TRect> then //TRect support implemented in demo project

There are various reasons for this:

* The same sort of data might be readable from more than one format. For example, plain text might be on the clipboard as 'Ansi' encoded, Unicode encoded, or both. Likewise, a FMX TBitmap can be read from any of cfPNG, cfTIFF, cfJPEG, etc., or a suitable file or virtual file.
* The 'normal' format for a given type of data may vary between platforms. For instance, on Windows, asking whether a TBitmap can be read will typically come down to is same thing as whether CF_BITMAP/cfBitmap is available, due to the fact CF_BITMAP is the 'baseline' format for raster graphics on Windows. However, the sort of data it actually corresponds to is a Windows device dependant bitmap (DDB), which by definition is a Windows specific format.
* Both Windows and OS X will generate compatibility formats on demand, however they can so inconsistently. For example, Windows will not generate CF_UNICODETEXT/cfUnicodeText data when just CF_TEXT/cfAnsiText (or vice versa) is made available through a drag and drop data object. Since CCR.Clipboard provides TClipboard-based drag and drop functionality a consistent approach is necessary.

Custom formats
--------------

While as a 'consumer' of TClipboard use of formats directly should be avoided if possible, as a 'provider' to TClipboard of support for additional types the ability to define custom formats is a must. Do so via a call to TClipboard.RegisterFormat, which takes a string identifier and returns a TClipboardFormat. On OS X or iOS the identifier will ideally be a UTI (Uniform Type Identifier), and on OS X specifically a UTI you have registered for a custom file extension in the application's Info.plist file. On all platforms however a custom format name can technically be anything:

	interface
	
	uses
	  CCR.Clipboard;
	
	var
	  cfMyFormat: TClipboardFormat;
	
	implementation
	
	initialization
	  cfMyFormat := TClipboard.RegisterFormat('com.ccr.myformat');
	end.

If you want you can also give the format a friendlier description by passing a second string to RegisterFormat; this will then be available via the format's Description property as noted above:

	cfMyFormat := TClipboard.RegisterFormat('com.ccr.myformat', 'My Custom Format');
	ShowMessage(cfMyFormat.Name);        //com.ccr.myformat
	ShowMessage(cfMyFormat.Description); //My Custom Format
	
For more information on adding TClipboard support for additional types, see the 'Clippers' page.