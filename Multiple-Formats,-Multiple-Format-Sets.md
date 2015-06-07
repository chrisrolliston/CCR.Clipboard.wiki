Copying
-------

The model for assigning data in multiple formats is the same as it is using the stock VCL TClipboard - wrap several assignment calls in an Open/Close block:

	Clipboard.Open;
	try
	  Clipboard.AsText := 'Hello world';
	  Clipboard.Assign(Image1.Bitmap);
	finally
	  Clipboard.Close;
	end;

On Apple platforms the the OS also supports assigning multiple format sets ('pasteboard items'). In practice this is best seen as the ability to assign multiple instances of the same format. For example, the following assigns two separate pieces of plain text on OS X or iOS:

	Clipboard.Open;
	try
	  Clipboard.AssignText('First');
	  Clipboard.AssignText('Second');
	finally
	  Clipboard.Close;
	end;

Since multiple format sets are not supported generically on Windows, on that platform the second assignment here will just override the first. Nevertheless, even Windows supports copying multiple files and/or virtual files:

	Clipboard.Open;
	try
	  Clipboard.AssignFile('C:\Test\Foo.txt');
	  Clipboard.AssignFile('C:\Test\Bar.txt');
	  Clipboard.AssignVirtualFile('A.dat', BytesA);
	  Clipboard.AssignVirtualFile('B.dat', BytesB);
	finally
	  Clipboard.Close;
	end;

Pasting
-------

Pasting broadly follows the Apple model: if you don't care for multiple instances of a given format, you are free to still use the traditional access methods or properties that assume a maximum of one instance:

	S := Clipboard.AsText;    //if more than one item of text, first is returned
	Bitmap.Assign(Clipboard); //ditto if more than one bitmap can be read

Otherwise, use a GetXXX method as appropriate:

	//Display all pieces of text on the clipboard
	for S in Clipboard.GetText do
	  ShowMessage(S);
	
	//Display all names of files on the clipboard
	for S in Clipboard.GetFileNames do
	  ShowMessage(S);
	
	//Enumerate all instances of a custom format
	Clipboard.GetBytes(cfMyCustomFormat,
	  procedure (const Data: TBytes; var LookForMore: Boolean)
	  begin
	    //... work with Data
	  end);
	
	//load readable bitmaps into a TObjectList
	FBitmaps.Clear;
	Clipboard.GetObjects<TBitmap>(
	  procedure (const AssignTo: TProc<TBitmap>; var LookForMore: Boolean)
	  var
	    Bitmap: TBitmap;
	  begin
	    Bitmap := TBitmap.Create;
	    FBitmaps.Add(Bitmap);
	    AssignTo(Bitmap);
	  end);

With the callback variants, the second paramater will default to True - set it to False if you don't want TClipboard to try and read any more instances:

	Clipboard.GetBytes(cfMyCustomFormat,
	  procedure (const Data: TBytes; var LookForMore: Boolean)
	  begin
	    //... work with Data
	    LookForMore := False; //that's enough
	  end);

### GetObjects

For GetObjects to work the class requested requires a 'clipper' to have been registered for either itself or an ancestor. When readable data is available, calling GetObjects and breaking off after the first instance is read is equivalent to calling Assign(Clipboard) on the destination object:

	Bitmap.Assign(Clipboard);

	Clipboard.GetObjects<TBitmap>(
	  procedure (const AssignTo: TProc<TBitmap>; var LookForMore: Boolean)
	  begin
	    AssignTo(Bitmap);
	    LookForMore := False;
	  end);

When there is no readable data however GetObjects will return silently where Assign would raise an exception.

While by default one can expect GetObjects to return a maximum of one readable object on Windows given platform limitations on multiple format sets, whether it does or not is dependant on how the clipper is implemented. Since the clippers for TBitmap (and in the VCL, other TGraphic descendants and TPicture too) look for readable files and virtual files on the clipboard as well as relevant in-memory formats, this means GetObjects<TBitmap> may return more than one graphic even on Windows, e.g. if multiple .bmp files have been copied.

Format sets
-----------

You can determine at runtime whether the current platform supports copying multiple instances of any given format by checking the TClipboard.SupportsMultipleFormatSets method. In the following example it is used to determine whether an array of strings would be best copied as an array or a single, concatenated string:

	procedure CopyStrings(const Strs: array of string);
	var
	  S: string;
	begin
	  if not Clipboard.SupportsMultipleFormatSets then
	    Clipboard.AsText := string.Join(SLineBreak, Strs)
	  else
	  begin
	    Clipboard.Open;
	    try
	      for S in Strs do
	        Clipboard.AssignText(S);
	    finally
	      Clipboard.Close;
	    end;
	  end;
	end;

If SupportsMultipleFormatSets returns True, then the NewFormatSet and EnumFormatSets methods become available to call as well. The first is used while writing to a TClipboard, and forces a new 'item' at the NSPasteboard/UIPasteboard level (the pasteboard API is what TClipboard wraps on OS X and iOS). For example, consider the following code:

	Clipboard.Open;
	try
	  Clipboard.AssignText('Hello');
	  Clipboard.Assign(cfCustomFormat, BytesOf('Test'));
	  Clipboard.AssignText('World');
	finally
	  Clipboard.Close;
	end;

On OS X, this will put two items onto the clipboard; item 1 will contain text and the custom format, and item 2 just text. Now consider this variant:

	Clipboard.Open;
	try
	  Clipboard.AssignText('Hello');
	  Clipboard.NewFormatSet; //!!! added
	  Clipboard.Assign(cfCustomFormat, BytesOf('Test'));
	  Clipboard.AssignText('World');
	finally
	  Clipboard.Close;
	end;

Here two items will be added once again. However, now item 1 will contain just text, and item 2 will contain both text and the custom format.

Note that while calling NewFormatSet will always ensure an item break, the absense of a NewFormatSet call will not ensure *no* item break. This is for a couple of reasons:

1. Adding the same format twice will cause an implicit NewFormatSet call to prevent the first assignment being overwritten.

2. Certain types have multiple standard formats, so are written as their own format sets. In particular, file names and URLs are copied both as themselves (cfFileName/cfURL) and as plain text (cfUTF8Text) on OS X.

If you find the second point slightly odd, ultimately the reason is because the underlying pasteboard API is just ambivalent in how it conceptualises a clipboard:

- As an array of generic 'items' that each contain (or may provide) data in one or more formats
- As an array of typed objects, each supporting one or more formats
- As an array of format/object dictionaries

The behaviour of TClipboard merely reflects this.

EnumFormatSets
--------------

To read TClipboard data in an item-by-item manner, call EnumFormatSets. As alluded to earlier this requires SupportsMultipleFormatSets to return True; if the platform doesn't support multiple format sets then calling EnumFormatSets will cause an exception to be raised. The following example enumerates each clipboard item, and outputs summary information (including what formats each item can return) to a TMemo:

	procedure TForm1.btnEnumItemsClick(Sender: TObject);
	var
	  ClipFormat: TClipboardFormat;
	  FormatsPerItem: TList<TArray<TClipboardFormat>>;
	  I: Integer;
	begin
	  if not TClipboard.SupportsMultipleFormatSets then
	  begin
	    ShowMessage('Platform does not support multiple format sets!');
	    btnEnumItems.Enabled := False;
	  end;
	  FormatsPerItem := TList<TArray<TClipboardFormat>>.Create;
	  try
	    Clipboard.EnumFormatSets(
	      procedure (const Formats: TArray<TClipboardFormat>;
	        const GetBytes: TFunc<TClipboardFormat, TBytes>; var LookForMore: Boolean)
	      begin
	        FormatsPerItem.Add(Formats);
	      end);
	    if FormatsPerItem.Count = 0 then
	      memOutput.Text := 'Clipboard is empty!'
	    else
	    begin
	      memOutput.Text := Format('Clipboard contains %d item(s):',
	        [FormatsPerItem.Count]);
	      for I := 0 to FormatsPerItem.Count - 1 do
	      begin
	        memOutput.Lines.Add('');
	        memOutput.Lines.Add(Format('Item %d has %d format(s) -',
	          [Succ(I), Length(FormatsPerItem[I])]));
	        for ClipFormat in FormatsPerItem[I] do
	          memOutput.Lines.Add(ClipFormat.Name);
	      end;
	    end;
	  finally
	    FormatsPerItem.Free;
	  end;
	end;

Say you assigned some text and a file to the clipboard; the above code would then produce the following output on OS X:

	Clipboard contains 2 item(s):

	Item 1 has 1 format(s) -
	public.utf8-plain-text

	Item 2 has 2 format(s) -
	public.file-url
	public.utf8-plain-text