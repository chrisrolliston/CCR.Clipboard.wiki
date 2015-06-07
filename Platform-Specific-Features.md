In general, TClipboard features are surfaced in a platform-neutral way by the top-level CCR.Clipboard unit. The odd piece of less common, platform-specific functionality is found in the platform-specific units underneath however.

OS X and iOS
------------

### Clippers for TAlphaColor and TAlphaColorF

For XE6 and up, on Apple platforms a clipper is registered by default for the TAlphaColor and TAlphaColorF types. Internally this reads and writes NSColor (OS X) or UIColor (iOS) objects as applicable:

	Clipboard.Assign(rctFoo.Fill.Color);
	actPasteColor.Enabled := Clipboard.HasFormatFor<TAlphaColor>;
	Clipboard.GetValues<TAlphaColor>(
	  procedure (const Color: TAlphaColor; var LookForMore: Boolean)
	  begin
	    rctBar.Fill.Color := Color;
	    LookForMore := False;
	  end);

The (shared) format identifier is cfColor, defined in the CCR.Clipboard.Apple unit. As with other types testing HasFormatFor against the destination type, as shown above, is preferred though.
 
### Additonal TClipboard singletons

On both OS X and iOS there is a special system-managed clipboard ('pasteboard' in Apple parlance) for search text, and on OS X, further clipboards for dragged data and certain other things too. As a convenience TClipboard singletons for them are defined in the CCR.Clipboard.Apple unit:

	uses
	  CCR.Clipboard.Apple;
	
	procedure Foo;
	begin
	  ShowMessageFmt('The last search term entered in a native ' +
	    'Cocoa application was ''%s''', [FindClipboard.AsText]);
	end;

In the find clipboard case the native behaviour is for it to get populated on every user-initiated document search action. For example, search for 'Hello world' in TextEdit or on a webpage in Safari, and `FindClipboard.AsText` will return 'Hello world'. In the case of the drag clipboard this is used for all system-based drag and drop operations, with the data that was last dragged hanging around until a new drag operation begins.

### Custom 'standalone' TClipboard instances

On Apple platforms the OS supports system-managed custom pasteboards that can be created, written to and read from using TClipboard:

	uses
	  CCR.Clipboard.FMX.iOS, CCR.Clipboard.FMX.Mac;
	
	const
	  CustomClipboardName = 'DemoCorp.SuperWidgetApp.DataStore';
	  
	procedure WriteToCustomClipboard(SomeBitmap: TBitmap);
	var
	  Clipboard: TClipboard;
	begin
	  //name is arbitrary at the API level
	  Clipboard := TClipboard.CreateForPasteboard(CustomClipboardName);
	  try
	    Clipboard.Open;
	    try
	      Clipboard.AssignText('Hello custom pasteboard world!');
	      Clipboard.Assign(SomeBitmap);
	    finally
	      Clipboard.Close;
	    end;
	  finally
	    Clipboard.Free;
	  end;
	end;
	
	procedure ReadFromCustomClipboard(var Text: string; Bitmap: TBitmap);
	var
	  Clipboard: TClipboard;
	begin
	  Clipboard := TClipboard.CreateForPasteboard(CustomClipboardName);
	  try
	    if Clipboard.HasText then
	      Text := Clipboard.AsText;
	    if Clipboard.HasFormatFor(TBitmap) then
	      Bitmap.Assign(Clipboard);
	  finally
	    Clipboard.Free;
	  end;
	end;

The functionality of a TClipboard created in this way is identical to that of a standard instance.

Traditionally custom pasteboards could be used for interprocess communication, however app sandboxing rather curtails this capability (see Apple's pasteboard documentation for more details). Nevertheless, data written to a custom pasteboard will still persist between app runs.

Windows
-------

### Reading and writing an arbitrary IDataObject as a TClipboard

On Windows TClipboard is in essence a wrapper for a COM object implementing IDataObject. While there is no concept of system-managed custom clipboards on Windows like there is on Apple platforms, if you have an IDataObject and wish to access it as a TClipboard, you can. To do so add either CCR.Clipboard.VCL or CCR.Clipboard.FMX.Win to your uses clause as applicable, and the CreateForDataObject class method will be brought into scope:

	var
	  Clipboard: TClipboard;
	  DataObj: IDataObject;
	  OldText: string;
	 begin
	   DataObj := //...
	   Clipboard := TClipboard.CreateForDataObject(DataObj);
	   try
	     OldText := Clipboard.AsText;
	     Clipboard.Open;
	     try
	       Clipboard.Assign(SomeBitmap);
	       Clipboard.AssignText('Hello world');
	      finally
	        Clipboard.Close;
	      end;
	   finally
	     Clipboard.Free;
	   end;

Essentially all TClipboard functionality will be available for both reading and writing, however change notifications and the ChangeCount property won't be. Also, if you do delay-rendered writes the TClipboard wrapper should outlive the IDataObject being wrapped since most of the book-keeping is on the TClipboard side.

### IDataObject enumeration

By design TClipboard does not surface the IDataObject it wraps directly. However, you can enumerate its contents at the FORMATETC level by calling EnumDataObject:

	uses
	  CCR.Clipboard.VCL; //or CCR.Clipboard.FMX.Win
	  
	Clipboard.EnumDataObject(
	  procedure (const DataObject: IDataObject;
	    const FormatEtc: TFormatEtc; var LookForMore: Boolean)
	  begin
	    //...
	  end);

Do not keep hold of the IDataObject reference when enumerating the system clipboard like this though because the value will be transient.

### Getting and setting as THandle

The TClipboard of Vcl.Clipbrd has GetAsHandle and SetAsHandle methods for getting and setting custom data. Primarily for backwards compatibility, the class helper for TClipboard introduced by CCR.Clipboard.VCL and CCR.Clipboard.FMX.Win provide very similar methods that take a TClipboardFormat argument:

	uses
	  WinApi.Windows, CCR.Clipboard.VCL;
	  
	function GetDDBFromClipboard: HBITMAP;
	begin
	  Result := Clipboard.GetAsHandle(cfBitmap);
	end;
	
	procedure SetDDBToClipboard(DDB: HBITMAP);
	begin
	  Clipboard.SetAsHandle(cfBitmap, DDB);
	end;

A delay renderered version of SetAsHandle is also included:

	Clipboard.SetAsHandleDelayed(cfMyCustomFormat,
	  function : THandle
	  var
	    Ptr: PByte;
	  begin
	    Result := GlobalAlloc(GMEM_MOVEABLE or GMEM_DDESHARE or GMEM_ZEROINIT, SomeSize);
	    Ptr := GlobalLock(Result);
	    try
	      //...
	    finally
	      GlobalUnlock(Result);
	    end
	  end);

Nevertheless, other things being equal the need to use these methods should be vary rare given their primary purpose in the standard VCL TClipboard (getting and setting custom data) is fulfilled by higher level assignment methods in the CCR.Clipboard implementation.