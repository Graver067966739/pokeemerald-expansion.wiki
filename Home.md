# Adding outfits to outfit box

### Intro
This is a tutorial based around and regarding Mudskip's [outfit-rhh](https://github.com/mudskipper13/pokeemerald/tree/outfits-rhh) ie. Emerald Expansion.
It is not complete as of yet, but right now it outlines the process for adding new outfits in the form of overworld sprites, which is arguably the meat of the project. By the end of this tutorial, if followed correctly, you should have at least 1 fully functional outfit (all overworld anims) for both genders added to your outfit box, but nothing's to say you couldn't duplicate instructions and do many outfits in bulk. There are a few of the smaller details missing as of now, like trainer pics and such but they should be relatively easy to figure out until then.

To start you will obviously need the respective gen 3 style sprite sheets which make up the main character, that is walking, running, fishing, surfing etc. You will also preferably want them for both genders, because the intitial set up is mirrored, but will eventually converge.

This tutorial assumes that you have all needed sprites in order to avoid error codes, but if not and you still want to carry through with this tutorial, I do recommend you instead use the base `Brendan and May Sprites` as placeholders as after building all this framework you can very easily swap out the `.pngs` at a later time.

> [!TIP]
> I'm adding this after the fact. If you are using a different name for you sprites other than the generic one's I have chosen for this tutorial. Please do yourself a favour and run any long blocks of code through an editor which supports "find and replace". Anyway's cheers and I hope this helps!
-ps I'm still working out the kinks in this tutorial, please ensure you back up your game before attempting

So without further ado, let's begin.


## Adding the graphics
### Step 1:

Go into `graphics/object_events/pics/people` and create 2 new folders. 
For this tutorial I am going to name the folders `brendan3` & `may3`, but you can obviously name them what you want. These folders will contain 1 outfit for Brendan and 1 for May respectively.


In your new folders, drag or paste in all the needed .png files ie. walking, running, fishing etc. to make up each character.

### Step 1.5:

If your sprites are using an existing palette, you can skip this step, otherwise go to the `graphics/object_events/palettes` folder.
If your Male/Female sprites share a palette, drag your `outfit3.pal` here. If they don't share a palette, drag in your respective 
`brendan3.pal` & `may3.pal`. Again name them what you want.

### Step 2:

Next go into `spritesheet_rules.mk` and add these lines below Brendan:
```C
$(OBJEVENTGFXDIR)/people/brendan3/walking.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 2 -mheight 4

$(OBJEVENTGFXDIR)/people/brendan3/running.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 2 -mheight 4

$(OBJEVENTGFXDIR)/people/brendan3/field_move.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/brendan3/surfing.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/brendan3/mach_bike.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/brendan3/acro_bike.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/brendan3/fishing.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/brendan3/watering.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/brendan3/underwater.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4
```

And then add these lines below May:
```C
$(OBJEVENTGFXDIR)/people/may3/walking.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 2 -mheight 4

$(OBJEVENTGFXDIR)/people/may3/running.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 2 -mheight 4

$(OBJEVENTGFXDIR)/people/may3/field_move.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/may3/surfing.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/may3/mach_bike.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/may3/acro_bike.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/may3/fishing.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/may3/watering.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4

$(OBJEVENTGFXDIR)/people/may3/underwater.4bpp: %.4bpp: %.png
	$(GFX) $< $@ -mwidth 4 -mheight 4
```

ok now to the next step

## Hooking up the graphics
### Step 3:
Next go into `src/data/object_events/object_event_graphics.h` and add these lines under Brendan:
```C
const u32 gObjectEventPic_Brendan3NormalRunning[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/walking.4bpp", "graphics/object_events/pics/people/brendan3/running.4bpp");
const u32 gObjectEventPic_Brendan3FieldMove[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/field_move.4bpp");
const u32 gObjectEventPic_Brendan3Surfing[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/surfing.4bpp");
const u32 gObjectEventPic_Brendan3Underwater[] = INCBIN_U32("graphics/object_events/pics/people/brendan/underwater.4bpp");
const u32 gObjectEventPic_Brendan3MachBike[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/mach_bike.4bpp");
const u32 gObjectEventPic_Brendan3AcroBike[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/acro_bike.4bpp");
const u32 gObjectEventPic_Brendan3Fishing[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/fishing.4bpp");
const u32 gObjectEventPic_Brendan3Watering[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/watering.4bpp");
const u32 gObjectEventPic_Brendan3Decorating[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/decorating.4bpp");
```
And then add these lines below May:
```C
const u32 gObjectEventPic_May3NormalRunning[] = INCBIN_U32("graphics/object_events/pics/people/may3/walking.4bpp", "graphics/object_events/pics/people/may3/running.4bpp");
const u32 gObjectEventPic_May3FieldMove[] = INCBIN_U32("graphics/object_events/pics/people/may3/field_move.4bpp");
const u32 gObjectEventPic_May3Surfing[] = INCBIN_U32("graphics/object_events/pics/people/may3/surfing.4bpp");
const u32 gObjectEventPic_May3Underwater[] = INCBIN_U32("graphics/object_events/pics/people/brendan/underwater.4bpp");
const u32 gObjectEventPic_May3MachBike[] = INCBIN_U32("graphics/object_events/pics/people/may3/mach_bike.4bpp");
const u32 gObjectEventPic_May3AcroBike[] = INCBIN_U32("graphics/object_events/pics/people/may3/acro_bike.4bpp");
const u32 gObjectEventPic_May3Fishing[] = INCBIN_U32("graphics/object_events/pics/people/may3/fishing.4bpp");
const u32 gObjectEventPic_May3Watering[] = INCBIN_U32("graphics/object_events/pics/people/may3/watering.4bpp");
const u32 gObjectEventPic_May3Decorating[] = INCBIN_U32("graphics/object_events/pics/people/may3/decorating.4bpp");
```
## Step 3.5:
Again, if your sprites are using an existing palette, you can skip this step, but if not then below the lines you just added, add one of these options:

If your Male/Female outfits share a palette (which they probably should if possible), then add this line:
```C
const u16 gObjectEventPal_Outfit3[] = INCBIN_U16("graphics/object_events/palettes/outfit3.gbapal");
 ```
If your sprites have their own respective palettes, add these lines:
```C
const u16 gObjectEventPal_Brendan3[] = INCBIN_U16("graphics/object_events/palettes/brendan3.gbapal");
const u16 gObjectEventPal_May3[] = INCBIN_U16("graphics/object_events/palettes/may3.gbapal");
```

## Step 4:

>Completely optional, but I like to run a `make` command here and build the `.gba` file. This autogenerates a few files based on the ones we just defined above.

Next head over to
`include/constants/event_objects.h` and just above:
```C
#define NUM_OBJ_EVENT_GFX                        262
```
Add this block:
```C
#define OBJ_EVENT_GFX_BRENDAN3_NORMAL            244
#define OBJ_EVENT_GFX_BRENDAN3_FIELD_MOVE        245
#define OBJ_EVENT_GFX_BRENDAN3_SURFING           246
#define OBJ_EVENT_GFX_BRENDAN3_UNDERWATER        247
#define OBJ_EVENT_GFX_BRENDAN3_FISHING           248
#define OBJ_EVENT_GFX_BRENDAN3_WATERING          249
#define OBJ_EVENT_GFX_BRENDAN3_MACH_BIKE         250
#define OBJ_EVENT_GFX_BRENDAN3_ACRO_BIKE         251
#define OBJ_EVENT_GFX_BRENDAN3_DECORATING        252

#define OBJ_EVENT_GFX_MAY3_NORMAL                253
#define OBJ_EVENT_GFX_MAY3_FIELD_MOVE            254
#define OBJ_EVENT_GFX_MAY3_SURFING               255
#define OBJ_EVENT_GFX_MAY3_UNDERWATER            256
#define OBJ_EVENT_GFX_MAY3_FISHING               257
#define OBJ_EVENT_GFX_MAY3_WATERING              258
#define OBJ_EVENT_GFX_MAY3_MACH_BIKE             259
#define OBJ_EVENT_GFX_MAY3_ACRO_BIKE             260
#define OBJ_EVENT_GFX_MAY3_DECORATING            261              
```
> [!Important]
>Please note that while you are free to re-name `BRENDAN3` & `MAY3` to anything you want, please keep this specific format:  `OBJ_EVENT_GFX_NAME_NORMAL` for each respective line. It requires a specific syntax, as may become apparent later.
>Also, I have previously modified this file unrelated to this tutorial, so please ensure that the numbers on the right (`244` to `262`) are aligned with your own numbers and ensure you leave the: `NUM_OBJ_EVENT_GFX` line last.

## Step 4.5:
Once again if you are not using a custom palette, you can safely skip this. If you are using a custom palette, in the same file, `include/constants/event_objects.h` just above:
```C
#define OBJ_EVENT_PAL_TAG_DYNAMIC                 0x1126
```
Add:
```C
#define OBJ_EVENT_PAL_TAG_OUTFIT3                 0x1125
```
Or:
```C
#define OBJ_EVENT_PAL_TAG_BRENDAN3                0x1125
#define OBJ_EVENT_PAL_TAG_MAY3                    0x1126
```
Depending on your use case. Adjust the numbers accordingly to your project.

## Step 5:
Next in `src\data\object_events\object_event_graphics_info_pointers.h` add these 2 blocks:
```C
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Normal;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3MachBike;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3AcroBike;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Surfing;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Underwater;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Fishing;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Watering;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3FieldMove;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Decorating;

extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Normal;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3MachBike;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3AcroBike;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Surfing;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Underwater;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Fishing;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Watering;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3FieldMove;
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Decorating;
```
Somewhere near the top below Brendan (Doesn't matter too much).
And then under:
```C
const struct ObjectEventGraphicsInfo *const gObjectEventGraphicsInfoPointers[NUM_OBJ_EVENT_GFX] = {
```
Add:
```C
    [OBJ_EVENT_GFX_BRENDAN3_NORMAL] =           &gObjectEventGraphicsInfo_Brendan3Normal,
    [OBJ_EVENT_GFX_BRENDAN3_MACH_BIKE] =        &gObjectEventGraphicsInfo_Brendan3MachBike,
    [OBJ_EVENT_GFX_BRENDAN3_ACRO_BIKE] =        &gObjectEventGraphicsInfo_Brendan3AcroBike,
    [OBJ_EVENT_GFX_BRENDAN3_SURFING] =          &gObjectEventGraphicsInfo_Brendan3Surfing,
    [OBJ_EVENT_GFX_BRENDAN3_UNDERWATER] =       &gObjectEventGraphicsInfo_Brendan3Underwater,
    [OBJ_EVENT_GFX_BRENDAN3_FISHING] =          &gObjectEventGraphicsInfo_Brendan3Fishing,
    [OBJ_EVENT_GFX_BRENDAN3_WATERING] =         &gObjectEventGraphicsInfo_Brendan3Watering,
    [OBJ_EVENT_GFX_BRENDAN3_FIELD_MOVE] =       &gObjectEventGraphicsInfo_Brendan3FieldMove,
    [OBJ_EVENT_GFX_BRENDAN3_DECORATING] =       &gObjectEventGraphicsInfo_Brendan3Decorating,

    [OBJ_EVENT_GFX_MAY3_NORMAL] =               &gObjectEventGraphicsInfo_May3Normal,
    [OBJ_EVENT_GFX_MAY3_MACH_BIKE] =            &gObjectEventGraphicsInfo_May3MachBike,
    [OBJ_EVENT_GFX_MAY3_ACRO_BIKE] =            &gObjectEventGraphicsInfo_May3AcroBike,
    [OBJ_EVENT_GFX_MAY3_SURFING] =              &gObjectEventGraphicsInfo_May3Surfing,
    [OBJ_EVENT_GFX_MAY3_UNDERWATER] =           &gObjectEventGraphicsInfo_May3Underwater,
    [OBJ_EVENT_GFX_MAY3_FISHING] =              &gObjectEventGraphicsInfo_May3Fishing,
    [OBJ_EVENT_GFX_MAY3_WATERING] =             &gObjectEventGraphicsInfo_May3Watering,
    [OBJ_EVENT_GFX_MAY3_FIELD_MOVE] =           &gObjectEventGraphicsInfo_May3FieldMove,
    [OBJ_EVENT_GFX_MAY3_DECORATING] =           &gObjectEventGraphicsInfo_May3Decorating,
```
Same thing, somewhere near the top below Brendan, doesn't really matter too much though.

## Step 5.5:
Another step for custom palettes. If you don't need you can skip :)
Next go to `src/event_object_movement.c` and under:
```C
static const struct SpritePalette sObjectEventSpritePalettes[] = {
```
Add either:
```C
{gObjectEventPal_Outfit3,                  OBJ_EVENT_PAL_TAG_OUTFIT3},
```
Or:
```C
{gObjectEventPal_Brendan3,                 OBJ_EVENT_PAL_TAG_BRENDAN3},
{gObjectEventPal_May3,                     OBJ_EVENT_PAL_TAG_MAY3},
```
Now we are back on track once again.

## Step 6:
Next go into `src/data/object_events/object_event_pic_tables.h` and below Brendan add this monstrosity:
```C
//Brendan3
static const struct SpriteFrameImage sPicTable_Brendan3Normal[] = {
    overworld_ascending_frames(gObjectEventPic_Brendan3NormalRunning, 2, 4),
};

static const struct SpriteFrameImage sPicTable_Brendan3MachBike[] = {
    overworld_ascending_frames(gObjectEventPic_Brendan3MachBike, 4, 4),
};

static const struct SpriteFrameImage sPicTable_Brendan3AcroBike[] = {
    overworld_ascending_frames(gObjectEventPic_Brendan3AcroBike, 4, 4),
};

static const struct SpriteFrameImage sPicTable_Brendan3Surfing[] = {
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 0),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 2),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 4),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 0),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 0),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 2),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 2),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 4),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 4),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 1),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 3),
    overworld_frame(gObjectEventPic_Brendan3Surfing, 4, 4, 5),
};

static const struct SpriteFrameImage sPicTable_Brendan3Underwater[] = {
    overworld_frame(gObjectEventPic_Brendan3Underwater, 4, 4, 0),
    overworld_frame(gObjectEventPic_Brendan3Underwater, 4, 4, 1),
    overworld_frame(gObjectEventPic_Brendan3Underwater, 4, 4, 2),
    overworld_frame(gObjectEventPic_Brendan3Underwater, 4, 4, 0),
    overworld_frame(gObjectEventPic_Brendan3Underwater, 4, 4, 0),
    overworld_frame(gObjectEventPic_Brendan3Underwater, 4, 4, 1),
    overworld_frame(gObjectEventPic_Brendan3Underwater, 4, 4, 1),
    overworld_frame(gObjectEventPic_Brendan3Underwater, 4, 4, 2),
    overworld_frame(gObjectEventPic_Brendan3Underwater, 4, 4, 2),
};

static const struct SpriteFrameImage sPicTable_Brendan3Watering[] = {
    overworld_frame(gObjectEventPic_Brendan3Watering, 4, 4, 0),
    overworld_frame(gObjectEventPic_Brendan3Watering, 4, 4, 2),
    overworld_frame(gObjectEventPic_Brendan3Watering, 4, 4, 4),
    overworld_frame(gObjectEventPic_Brendan3Watering, 4, 4, 1),
    overworld_frame(gObjectEventPic_Brendan3Watering, 4, 4, 1),
    overworld_frame(gObjectEventPic_Brendan3Watering, 4, 4, 3),
    overworld_frame(gObjectEventPic_Brendan3Watering, 4, 4, 3),
    overworld_frame(gObjectEventPic_Brendan3Watering, 4, 4, 5),
    overworld_frame(gObjectEventPic_Brendan3Watering, 4, 4, 5),
};

static const struct SpriteFrameImage sPicTable_Brendan3Decorating[] = {
    obj_frame_tiles(gObjectEventPic_Brendan3Decorating),
};

static const struct SpriteFrameImage sPicTable_Brendan3FieldMove[] = {
    overworld_ascending_frames(gObjectEventPic_Brendan3FieldMove, 4, 4),
};

static const struct SpriteFrameImage sPicTable_Brendan3Fishing[] = {
    overworld_ascending_frames(gObjectEventPic_Brendan3Fishing, 4, 4),
};


//May3
static const struct SpriteFrameImage sPicTable_May3Normal[] = {
    overworld_ascending_frames(gObjectEventPic_May3NormalRunning, 2, 4),
};

static const struct SpriteFrameImage sPicTable_May3MachBike[] = {
    overworld_ascending_frames(gObjectEventPic_May3MachBike, 4, 4),
};

static const struct SpriteFrameImage sPicTable_May3AcroBike[] = {
    overworld_ascending_frames(gObjectEventPic_May3AcroBike, 4, 4),
};

static const struct SpriteFrameImage sPicTable_May3Surfing[] = {
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 0),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 2),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 4),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 0),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 0),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 2),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 2),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 4),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 4),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 1),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 3),
    overworld_frame(gObjectEventPic_May3Surfing, 4, 4, 5),
};

static const struct SpriteFrameImage sPicTable_May3Underwater[] = {
    overworld_frame(gObjectEventPic_May3Underwater, 4, 4, 0),
    overworld_frame(gObjectEventPic_May3Underwater, 4, 4, 1),
    overworld_frame(gObjectEventPic_May3Underwater, 4, 4, 2),
    overworld_frame(gObjectEventPic_May3Underwater, 4, 4, 0),
    overworld_frame(gObjectEventPic_May3Underwater, 4, 4, 0),
    overworld_frame(gObjectEventPic_May3Underwater, 4, 4, 1),
    overworld_frame(gObjectEventPic_May3Underwater, 4, 4, 1),
    overworld_frame(gObjectEventPic_May3Underwater, 4, 4, 2),
    overworld_frame(gObjectEventPic_May3Underwater, 4, 4, 2),
};

static const struct SpriteFrameImage sPicTable_May3Watering[] = {
    overworld_frame(gObjectEventPic_May3Watering, 4, 4, 0),
    overworld_frame(gObjectEventPic_May3Watering, 4, 4, 2),
    overworld_frame(gObjectEventPic_May3Watering, 4, 4, 4),
    overworld_frame(gObjectEventPic_May3Watering, 4, 4, 1),
    overworld_frame(gObjectEventPic_May3Watering, 4, 4, 1),
    overworld_frame(gObjectEventPic_May3Watering, 4, 4, 3),
    overworld_frame(gObjectEventPic_May3Watering, 4, 4, 3),
    overworld_frame(gObjectEventPic_May3Watering, 4, 4, 5),
    overworld_frame(gObjectEventPic_May3Watering, 4, 4, 5),
};

static const struct SpriteFrameImage sPicTable_May3Decorating[] = {
    obj_frame_tiles(gObjectEventPic_May3Decorating),
};

static const struct SpriteFrameImage sPicTable_May3FieldMove[] = {
    overworld_ascending_frames(gObjectEventPic_May3FieldMove, 4, 4),
};

static const struct SpriteFrameImage sPicTable_May3Fishing[] = {
    overworld_ascending_frames(gObjectEventPic_May3Fishing, 4, 4),
};

static const struct SpriteFrameImage sPicTable_May3Decorating[] = {
    obj_frame_tiles(gObjectEventPic_May3Decorating),
};

static const struct SpriteFrameImage sPicTable_May3FieldMove[] = {
    overworld_ascending_frames(gObjectEventPic_May3FieldMove, 4, 4),
};

static const struct SpriteFrameImage sPicTable_May3Fishing[] = {
    overworld_ascending_frames(gObjectEventPic_May3Fishing, 4, 4),
};
```

## Step 7:
Next we are going to add a lot of tables in `src/data/object_events/object_event_graphics_info.h` I have a few things to point out and explain at the other side so please check that before you get too far.
I like to put this at the bottom of the file:
```C
//////////////////////////////////////////Outref///////////////////////////////////////
//Brendan3
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Normal = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 16,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_16x32,
    .subspriteTables = sOamTables_16x32,
    .anims = sAnimTable_BrendanMayNormal,
    .images = sPicTable_Brendan3Normal,
    .affineAnims = gDummySpriteAffineAnimTable,
};

const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3MachBike = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_BIKE_TIRE,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Standard,
    .images = sPicTable_Brendan3MachBike,
    .affineAnims = gDummySpriteAffineAnimTable,
};

const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3AcroBike = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_BIKE_TIRE,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_AcroBike,
    .images = sPicTable_Brendan3AcroBike,
    .affineAnims = gDummySpriteAffineAnimTable,
};

const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Surfing = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_NONE,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Surfing,
    .images = sPicTable_Brendan3Surfing,
    .affineAnims = gDummySpriteAffineAnimTable,
};

const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3FieldMove = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_FieldMove,
    .images = sPicTable_Brendan3FieldMove,
    .affineAnims = gDummySpriteAffineAnimTable,
};
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Underwater = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_PLAYER_UNDERWATER,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_NONE,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Standard,
    .images = sPicTable_Brendan3Underwater,
    .affineAnims = gDummySpriteAffineAnimTable,
};
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Fishing = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Fishing,
    .images = sPicTable_Brendan3Fishing,
    .affineAnims = gDummySpriteAffineAnimTable,
};
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Watering = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Standard,
    .images = sPicTable_Brendan3Watering,
    .affineAnims = gDummySpriteAffineAnimTable,
};
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_Brendan3Decorating = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 256,
    .width = 16,
    .height = 32,
    .paletteSlot = PALSLOT_NPC_SPECIAL,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = TRUE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_16x32,
    .subspriteTables = sOamTables_16x32,
    .anims = sAnimTable_Inanimate,
    .images = sPicTable_Brendan3Decorating,
    .affineAnims = gDummySpriteAffineAnimTable,
};

//May3
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Normal = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 16,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_16x32,
    .subspriteTables = sOamTables_16x32,
    .anims = sAnimTable_BrendanMayNormal,
    .images = sPicTable_May3Normal,
    .affineAnims = gDummySpriteAffineAnimTable,
};

const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3MachBike = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_BIKE_TIRE,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Standard,
    .images = sPicTable_May3MachBike,
    .affineAnims = gDummySpriteAffineAnimTable,
};

const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3AcroBike = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_BIKE_TIRE,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_AcroBike,
    .images = sPicTable_May3AcroBike,
    .affineAnims = gDummySpriteAffineAnimTable,
};

const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Surfing = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_NONE,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Surfing,
    .images = sPicTable_May3Surfing,
    .affineAnims = gDummySpriteAffineAnimTable,
};

const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3FieldMove = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_FieldMove,
    .images = sPicTable_May3FieldMove,
    .affineAnims = gDummySpriteAffineAnimTable,
};
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Underwater = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_PLAYER_UNDERWATER,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_NONE,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Standard,
    .images = sPicTable_May3Underwater,
    .affineAnims = gDummySpriteAffineAnimTable,
};
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Fishing = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Fishing,
    .images = sPicTable_May3Fishing,
    .affineAnims = gDummySpriteAffineAnimTable,
};
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Watering = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 512,
    .width = 32,
    .height = 32,
    .paletteSlot = PALSLOT_PLAYER,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_32x32,
    .subspriteTables = sOamTables_32x32,
    .anims = sAnimTable_Standard,
    .images = sPicTable_May3Watering,
    .affineAnims = gDummySpriteAffineAnimTable,
};
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3Decorating = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_OUTFIT3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_BRIDGE_REFLECTION,
    .size = 256,
    .width = 16,
    .height = 32,
    .paletteSlot = PALSLOT_NPC_SPECIAL,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = TRUE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_16x32,
    .subspriteTables = sOamTables_16x32,
    .anims = sAnimTable_Inanimate,
    .images = sPicTable_May3Decorating,
    .affineAnims = gDummySpriteAffineAnimTable,
};
```
Ok so that's a lot of repetition, I know there's definitely a more efficient way but I'm not your guy (at least not yet).
Anyway, depending on how you have set your sprites up thus far, you will need to be potentially modifying the values of these tables
> [!TIP]
> If you need to change any of these values, I would highly recommend pasting this code into an appropriate editor (I believe Rich Text Document is standard on Windows) and using the find and replace function with case match. This way you can edit all the values you need to in seconds. But also please ensure to still double check for errors with that method.

Now onto the values, I haven't explored the depths of them yet, but I will share the ones I do semi know and are relevant to this tutorial:
### .paletteTag: 
This determines what palette your sprite uses based on tags defined in `include\constants\event_objects.h`. If you have been following the half steps for adding a custom palette, you should be able to find your tag there and apply it.
### .reflectionPaletteTag: 
I haven't looked into it or bothered setting it up, but it seems evident that this will handle the palette of the player's reflections.
### .paletteSlot: 
I'm not sure if Dynamic Palettes obsoleted this but I left them default just in case.
### .tracks: 
The tracks you will leave in soft ground ie. footprints, bike tires etc. Would be cool for adding things like snowshoes or something similar.
### .images: 
Probably the most important, these reference which sprites will be shown for each of these tables and will correspond to the `sPicTable` we created in `object_event_pic_tables.h`.

Ok now we are going to hook this info up to the outfits. I will add more description to this section as I learn more.

## Outfits
### Step 8:
Inside of `include\constants\outfits.h`, just above 
```C
#define OUTFIT_COUNT 5
```
Add:
```C
#define OUTFIT_3 4
```
>Note: I previously added an outfit so your numbers might be different. Ensure they are properly ascending in your file.

Next, where you see:
```C 
OUTFIT_END   
```
Change the outfit on the end to the one you just added so it's:
```C
#define OUTFIT_END   OUTFIT_3
```

### Step 9:
Now, in `src\data\outfit_tables.h`, at the top, we define the name and description of our outfit:
```C
static const u8 sText_OutfitName_3[] = _("Fancy Attire");
static const u8 sText_OutfitDesc_3[] = _(
    "A nice\noutfit.");
```

Now under:
```C
const struct Outfit gOutfits[OUTFIT_COUNT] = {
```
You will see some tables defined, add this one under the last one. This will define your outfit:
```C
        [OUTFIT_3] = {
        .isHidden = FALSE,
        .prices = { 200, 500 },
        #if MODERN == 1
        .name = COMPOUND_STRING("Fancy Attire"),
        .desc = COMPOUND_STRING("A nice,\noutfit."),
        #else
        .name = sText_OutfitName_3,
        .desc = sText_OutfitDesc_3,
        #endif
        .trainerPics = TRAINER_ID(BRENDAN, MAY),
        .avatarGfxIds = AVATAR_GFX_ID(BRENDAN3, MAY3),
        .animGfxIds = ANIM_GFX_ID(BRENDAN3, MAY3),
        .iconsRM = REGION_MAP_GFX(Brendan, May),
        .iconsFP = sFrontierPassPlayerIcons_BrendanMay_Gfx,
    },
```

I won't explain this table as it is already commented in the script, but without going into detail, I will note that 
the `.avatarGfxIds = AVATAR_GFX_ID(BRENDAN3, MAY3)` line in the table above is related to the syntax I was discussing in the "Important" tab at the end of Step 4. So if you get any errors around this, ensure you have the correct syntax in those GFX tags.

And that's pretty much it as far as adding the outfits. They should now show up and be wearable, provided you unlock them, which is just a matter of setting up the `UnlockOutfit(OUTFIT_3);` command.

As a last small tip, if you for some reason decided only to add some of the sprites without using the base player ones as dummies; In this same file you can define tags as other tags in order to borrow from them until you do add the rest. But as I said it's way less tedious to add them in bulk as I hope you can see, going back and having to add a missed table for a certain sprite would suck.
Anyway, here's an example of temporarily redefining:
ex: 
```C
    #define OBJ_EVENT_GFX_MAY3_ACRO_BIKE     OBJ_EVENT_GFX_MAY_ACRO_BIKE
```
You can find a full list of these in the script.

If there's something I missed, any errors, or you find a more efficient way to do this, please let me know, and I will try to improve it. I am usually around the Aqua Hideout Discord as Graver. 
I am also still learning myself so I claim no authority 👍     
