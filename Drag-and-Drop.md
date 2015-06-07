The CCR.Clipboard.FMX and CCR.Clipboard.VCL units extend the core TClipboard code to provide a TClipboard-based abstraction over the platform-native drag and drop APIs for Windows and OS X. In the VCL case this supplements standard VCL drag and drop, in the FMX one it replaces the stock FMX implementation. The FMX version also requires XE6 or later.

In both cases data is read and written from system drag and drop objects using a specially- instantiated TClipboard object that nevertheless supports almost exactly the same features as the Clipboard singleton. As such, delayed rendering, virtual files, custom clippers and so forth will all work; the only features not supported are change notifications and (on Windows) the ChangeCount property.

Given framework differences the interface for TClipboard-based drag and drop does nevertheless differ slightly between FMX and the VCL, so in the following we will take each in turn.

VCL
---

To drag a VCL control, handle its OnMouseDown event to call TClipboard.BeginDrag. This takes a reference to the control to be dragged, together with a callback method for populating a special TClipboard instance with data. For example, given an TImage called imgDragSource, you might handle its OnMouseDown event like so:

	procedure TMyForm.imgDragSourceMouseDown(Sender: TObject;
	  Button: TMouseButton; Shift: TShiftState; X, Y: Integer);
	begin
	  if Button = mbLeft then
	    TClipboard.BeginDrag(imgDragSource,
	      procedure (Clipboard: TClipboard)
	      begin
	        Clipboard.Assign(imgDragSource.Picture);
	      end);
	end;

More than one format can be assigned if desired. For example, the following assigns some RTF both as in-memory RTF data and a virtual .rtf file:

	const
	  RTFToDrag = 
	    '{\rtf1\ansi\deff0' + sLineBreak +
	    '{\colortbl;\red0\green0\blue0;\red255\green0\blue0;}' + sLineBreak +
	    'This is a test:\line' + sLineBreak +
	    '\cf2' + sLineBreak + 'Oh yes it is\line}';
	
	procedure TMyForm.lblDragSourceMouseDown(Sender: TObject;
	  Button: TMouseButton; Shift: TShiftState; X, Y: Integer);
	begin
	  if Button = mbLeft then
	    TClipboard.BeginDrag(lblDragSource,
	      procedure (Clipboard: TClipboard)
	      begin
	        Clipboard.AssignRTF(RTFToDrag);
	        Clipboard.AssignVirtualFile('Example.rtf', RTFToDrag,
	          TEncoding.UTF8, [tfNeverOutputBOM]);
	      end);
	end;

While including one would be harmless, an explicit Open/Close block isn't required because the callback is wrapped in one behind the scenes.

### Dropping

To allow a VCL to be a drop target - in other words, to be able to receive dragged data - 
it needs to be registered as such with TClipboard:

	constructor TMyForm.FormCreate(Sender: TObject);
	begin
	  TClipboard.RegisterDropTargets([lblDropTarget, imgDropTarget]);
	end;

Internally this will pass the window handle (the control's own if it is a TWinControl descendant, the parent's if not) to the WinAPI RegisterDragDrop function. To actually receive drag and drop notifications, handle the regular VCL drag/drop events, specifically DragOver to determine if data being dragged can be dropped, and DragDrop to do the actual dropping. The TClipboard representing the drag data will be passed as the Source argument. For example, the following handles these events in the case of a TImage:

	procedure TMyForm.imgDropTargetDragOver(Sender, Source: TObject; X, Y: Integer;
	  State: TDragState; var Accept: Boolean);
	begin
	  Accept := (Source is TClipboard) and TClipboard(Source).HasFormatFor(TPicture);
	end;

	procedure TMyForm.imgDropTargetDragDrop(Sender, Source: TObject; X, Y: Integer);
	begin
	  imgDropTarget.Picture.Assign((Source as TClipboard));
	end;

With this code the TImage will accept pictures being dragged on it from Word, image files being dragged on it from Explorer, and so on.

FMX
---

Where with the VCL you need to explicitly register drop targets, with FMX you need to explicitly register the form for TClipboard-based drag and drop in general:

	procedure TMyForm.FormCreate(Sender: TObject);
	begin
	  if TClipboard.SupportsDragAndDrop then
	    TClipboard.RegisterForDragAndDrop(Self);
	end;

Having done this, the simplest way to enable dragging a control is to set its DragMode property to dmAutomatic in the Object Inspector. So long as the control's protected GetData method returns something sensible (e.g. for a TImage it returns the Bitmap property), this will be the data that gets dragged.

Customising this behaviour can be done in two ways. The first is to use the VCL syntax presented earlier - put DragMode back to dmManual, and handle the control's OnMouseDown event to start a drag operation explicitly:

	procedure TMyForm.imgDragSourceMouseDown(Sender: TObject;
	  Button: TMouseButton; Shift: TShiftState; X, Y: Single);
	begin
	  if Button = TMouseButton.mbLeft then
	    TClipboard.BeginDrag(imgDragSource,
	      procedure (Clipboard: TClipboard)
	      begin
	        Clipboard.Assign(imgDragSource.Bitmap);
	        Clipboard.AssignVirtualFile('Example.png', imgDragSource.Bitmap);
	      end);
	end;

Alternatively you can keep DragMode as dmAutomatic and assign a handler for the control in TClipboard's OnGetData event array:

	constructor TMyForm.FormCreate(Sender: TObject);
	begin
	  TClipboard.RegisterForDragAndDrop(Self);
	  TClipboard.OnGetDragData[imgDragSource1] := ImageGetDragData;
	  TClipboard.OnGetDragData[imgDragSource2] := ImageGetDragData;
	end;
	
	procedure TMyForm.ImageGetDragData(DraggedObject: TObject; Clipboard: TClipboard);
	var
	  Bitmap: TBitmap;
	begin
	  Bitmap := (DraggedObject as TImage).Bitmap;
	  Clipboard.Assign(Bitmap);
	  Clipboard.AssignVirtualFile(TImage(DraggedObject).Name + '.png', Bitmap);
	end;

If you want, you can do a bit of both - have DragMode set to dmManual, provide an OnGetData handler at the TClipboard level, and explicitly call BeginDrag without providing a callback:

	procedure TMyForm.imgDragSourceMouseDown(Sender: TObject;
	  Button: TMouseButton; Shift: TShiftState; X, Y: Single);
	begin
	  if Button = TMouseButton.mbLeft then
	    TClipboard.BeginDrag(imgDragSource);
	end;

If you assign an OnGetData handler and use BeginDrag *with* a callback then the callback will trump the event handler; without, and the event handler is used.

### Dropping

Once a form has been registered for TClipboard-based drag and drop, the OnDragEnter, OnDragLeave, OnDragOver and OnDragDrop events of all controls on it will receive a TClipboard object for their Data.Source argument:

	procedure TMyForm.imgDropTargetDragOver(Sender: TObject;
	  const Data: TDragObject; const Point: TPointF; var Operation: TDragOperation);
	begin
	  if (Data.Source is TClipboard) and TClipboard(Data.Source).HasFormatFor<TBitmap> then
	    Operation := TDragOperation.Copy
	  else
	    Operation := TDragOperation.None;
	end;

	procedure TMyForm.imgDropTargetDragDrop(Sender: TObject;
	  const Data: TDragObject; const Point: TPointF);
	begin
	  imgDropTarget.Bitmap.Assign(Data.Source as TClipboard);
	end;

This is a change to standard FMX behaviour, which passes nil if the drag source is external or a reference to the source control if internal. Using the TClipboard approach you can retrieve the latter via the ObjectBeingDragged property instead. For example, if a TImage is both a drag source and a drop target, you might optimise drops to avoid roundtrips like so:

	procedure TMyForm.imgMultifariousDragDrop(Sender: TObject;
	  const Data: TDragObject; const Point: TPointF);
	var
	  Clipboard: TClipboard;
	begin
	  Clipboard := Data.Source as TClipboard;
	  if Clipboard.ObjectBeingDragged <> Sender then
	    imgMultifarious.Bitmap.Assign(Clipboard);
	end;

In addition to changing the meaning of the Source field, the TClipboard code by default also avoids setting the TDataObject record's Files and Data fields. This is to avoid implicitly invoking any delay renderers unnecessarily. If you want a list of files being dragged, use the TClipboard interface for that instead:

	procedure TMyForm.memFileDropTargetDragDrop(Sender: TObject;
	  const Data: TDragObject; const Point: TPointF);
	var
	  Clipboard: TClipboard;
	  FN: TFileName;
	begin
	  Clipboard := Data.Source as TClipboard;
	  for FN in Clipboard.GetFileNames do
	    //...
	end;

If for backwards compatibility reasons you nevertheless need the TDragObject record to be set per standard FMX behaviour, update TClipboard.DragDropOptions accordingly:

	TClipboard.DragDropOptions := [TClipboardDragDropOption.LegacyDragObject];

This will lose you direct access to the TClipboard object representing the data being dragged inside the DragOver and DragDrop event handlers. To cover this, keep hold of the IClipboardDropInfo instance returned by RegisterForDragAndDrop:

	type
	  TMyCompatForm = class(TForm)
	  //...
	  strict private
	    FDropInfo: IClipboardDropInfo;
	  end;
	  
	implementation
	
	constructor TMyForm.FormCreate(Sender: TObject);
	begin
	  FDropInfo := TClipboard.RegisterForDragAndDrop(Self);
	end;

IClipboardDropInfo contains a single property, Clipboard, that will return a valid value when a drag operation is in progress:

	procedure TMyForm.memFileDropTargetDragDrop(Sender: TObject;
	  const Data: TDragObject; const Point: TPointF);
	begin
	  for FN in FDropInfo.Clipboard.GetFileNames do
	    //...
	end;
