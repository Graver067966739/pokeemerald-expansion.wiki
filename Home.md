# Adding outfits to outfit box

### Brief intro
This is a tutorial based around and regarding Mudskip's [outfit-rhh](https://github.com/mudskipper13/pokeemerald/tree/outfits-rhh) ie. Emerald Expansion.
It is not complete as of yet, but right now it outlines the process for adding new outfits in the form of overworld sprites, which is arguably the meat of the project.

To start you will obviously need the respective gen 3 style sprite sheets which make up the main character, that is walking, running, fishing, surfing etc. You will also preferably want them for both genders, because the intitial set up is mirrored, but will eventually converge.

This tutorial assumes that you do have all needed sprites in order to avoid error codes, but if not, you can always use base Brendan and May Sprites as placeholders and very easily swap out the .png at a later time

So without further ado, let's begin.


## Adding the graphics
### Step 1:

Go into `graphics/object_events/pics` and create 2 new folders. 
For this tutorial I am going to name the folders `brendan3` & `may3`, but you can obviously name them what you want. These folders will contain 1 outfit for Brendan and 1 for May respectively.


In your new folders, drag or paste in all the needed .png files ie. walking, running, fishing etc. to make up each character.

### Step 1.5:

If your sprites are using an existing palette, you can skip this step, otherwise go to the `graphics/object_events/palettes` folder.
If your Male/Female sprites share a palette, drag your `outfit3.pal` here. If they don't share a palette, drag in your respective 
`brendan3.pal` & `may3.pal`. Again name them what you want.

### Step 2:

Next go into spritesheet_rules.mk and add these lines below Brendan:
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
const u32 gObjectEventPic_Brendan3MachBike[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/mach_bike.4bpp");
const u32 gObjectEventPic_Brendan3AcroBike[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/acro_bike.4bpp");
const u32 gObjectEventPic_Brendan3Fishing[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/fishing.4bpp");
const u32 gObjectEventPic_Brendan3Watering[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/watering.4bpp");
const u32 gObjectEventPic_Brendan3Decorating[] = INCBIN_U32("graphics/object_events/pics/people/brendan3/decorating.4bpp");
const u16 gObjectEventPal_Brendan3[] = INCBIN_U16("graphics/object_events/palettes/brendan3.gbapal");
```
And then add these lines below May:
```C
const u32 gObjectEventPic_May3NormalRunning[] = INCBIN_U32("graphics/object_events/pics/people/may3/walking.4bpp", "graphics/object_events/pics/people/may3/running.4bpp");
const u32 gObjectEventPic_May3FieldMove[] = INCBIN_U32("graphics/object_events/pics/people/may3/field_move.4bpp");
const u32 gObjectEventPic_May3Surfing[] = INCBIN_U32("graphics/object_events/pics/people/may3/surfing.4bpp");
const u32 gObjectEventPic_May3MachBike[] = INCBIN_U32("graphics/object_events/pics/people/may3/mach_bike.4bpp");
const u32 gObjectEventPic_May3AcroBike[] = INCBIN_U32("graphics/object_events/pics/people/may3/acro_bike.4bpp");
const u32 gObjectEventPic_May3Fishing[] = INCBIN_U32("graphics/object_events/pics/people/may3/fishing.4bpp");
const u32 gObjectEventPic_May3Watering[] = INCBIN_U32("graphics/object_events/pics/people/may3/watering.4bpp");
const u32 gObjectEventPic_May3Decorating[] = INCBIN_U32("graphics/object_events/pics/people/may3/decorating.4bpp");
const u16 gObjectEventPal_May3[] = INCBIN_U16("graphics/object_events/palettes/brendan3.gbapal");
```
## Step 3.5:
Again, if your sprites are using an existing palette, you can skip this step, but if not then below the lines you just added, add one of these options:

If your Male/Female outfits share a palette (which they probably should if possible), then add this line:
```C
const u16 gObjectEventPal_outfit3[] = INCBIN_U16("graphics/object_events/palettes/outfit3.gbapal");
 ```
If your sprites have their own respective palettes, add these lines:
```C
const u16 gObjectEventPal_Brendan3[] = INCBIN_U16("graphics/object_events/palettes/brendan3.gbapal");
const u16 gObjectEventPal_May3[] = INCBIN_U16("graphics/object_events/palettes/may3.gbapal");
```

## Step 4:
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
>Ensure for the above lines that you copy the exact case & syntax. There is some later code which needs it to be able to be correctly read.
>You can however still change the in between names: `MAY3` & `BRENDAN3` to whatever names you are using, JUST KEEP IT ALL CAPS THOUGH.
>Also, I have previously modified this file unrelated to this tutorial, so please ensure that the numbers on the right (244 to 262) are aligned with your own numbers and ensure you leave the .`NUM_OBJ_EVENT_GFX` line last:


                      
please note that while you are free to name MAY3 anything you want, please keep this specific format:  OBJ_EVENT_GFX_MAY3_NORMAL. It requires a scepecif syntax, as may become apparent later                
adjust the numbers accordingly.
if you are adding a custom palette also add
#define OBJ_EVENT_PAL_TAG_MAY3                    0x1125
just above 
#define OBJ_EVENT_PAL_TAG_DYNAMIC                 0x1126
updating the numbers at the end to correspond with placement

next in 
src\data\object_events\object_event_graphics_info_pointers.h
add this 
extern const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3;
and this
[OBJ_EVENT_GFX_MAY3_NORMAL] =              &gObjectEventGraphicsInfo_May3,
where OBJ_EVENT_GFX_MAY3_NORMAL matches the one you created in event_objects.h

next go to 
src > event_object_movement.c
and add     
{gObjectEventPal_May3,                  OBJ_EVENT_PAL_TAG_MAY3},

once again that was a deviation for a custom palette, now we are back on track once again

next go into src > data > object_events >  object_event_pic_tables.h
and add
static const struct SpriteFrameImage sPicTable_May3[] = {
    overworld_ascending_frames(gObjectEventPic_May3NormalRunning, 2, 4),
};

now go to src > data > object_events >  object_event_graphics_info.h
and add this table
const struct ObjectEventGraphicsInfo gObjectEventGraphicsInfo_May3 = {
    .tileTag = TAG_NONE,
    .paletteTag = OBJ_EVENT_PAL_TAG_MAY3,
    .reflectionPaletteTag = OBJ_EVENT_PAL_TAG_NONE,
    .size = 256,
    .width = 16,
    .height = 32,
    .paletteSlot = PALSLOT_NPC_SPECIAL,
    .shadowSize = SHADOW_SIZE_M,
    .inanimate = FALSE,
    .compressed = FALSE,
    .tracks = TRACKS_FOOT,
    .oam = &gObjectEventBaseOam_16x32,
    .subspriteTables = sOamTables_16x32,
    .anims = sAnimTable_BrendanMayNormal,
    .images = sPicTable_May3,
    .affineAnims = gDummySpriteAffineAnimTable,
};
.paletteTag will corespond to the palette your sprite uses, whether custom or standard
.images will correspond to the sPicTable to created in object_event_pic_tables.h

ok now we are going to add this info to the outfits code

inside of include\constants\outfits.h
add #define OUTFIT_MAY3 4
right above #define OUTFIT_COUNT 5
note the numbers on the end of both should be updated accordingly
and then where you see 
OUTFIT_END   
change it to match the last outfit
#define OUTFIT_END   OUTFIT_MAY3 

Now, in outfit_tables.h, add this:
static const u8 sText_OutfitName_May3[] = _("May the 3rd");
static const u8 sText_OutfitDesc_May3[] = _(
    "A basic,\nMay outfit.");
this is where you add a name for your outfit and a description
now go down and add this 
        [OUTFIT_MAY3] = {
        .isHidden = FALSE,
        .prices = { 200, 500 },
        #if MODERN == 1
        .name = COMPOUND_STRING("May3"),
        .desc = COMPOUND_STRING("A basic,\nMay outfit."),
        #else
        .name = sText_OutfitName_May3,
        .desc = sText_OutfitDesc_May3,
        #endif
        .trainerPics = TRAINER_ID(RUBY_SAPPHIRE_BRENDAN, RUBY_SAPPHIRE_MAY),
        .avatarGfxIds = AVATAR_GFX_ID(OUTFIT_RS_BRENDAN, MAY3),
        .animGfxIds = ANIM_GFX_ID(BRENDAN, MAY),
        .iconsRM = REGION_MAP_GFX(RSBrendan, RSMay),
        .iconsFP = sFrontierPassPlayerIcons_RSBrendanMay_Gfx,
    },
.name and .desc will correspond with the 2 you just defined above
inside .avatarGfxids in AVATAR_GFX_ID the brackets correspond to (Male,Female) respectively
As you can see, I've put MAY3 in the second bracket space. This actually corresponds to OBJ_EVENT_GFX_MAY3_NORMAL which we created earlier in event_objects.h and the  AVATAR_GFX_ID function handles converting MAY3 back into each corresponding string    

Note: If you decided not to create all GFX tags at once, you can optionally temporarily create a define like so:
    #define OBJ_EVENT_GFX_MAY3_ACRO_BIKE     OBJ_EVENT_GFX_BRENDAN_ACRO_BIKE
    #define OBJ_EVENT_GFX_MAY3_SURFING       OBJ_EVENT_GFX_BRENDAN_SURFING
    #define OBJ_EVENT_GFX_MAY3_UNDERWATER    OBJ_EVENT_GFX_BRENDAN_UNDERWATER
    #define OBJ_EVENT_GFX_MAY3_FIELD_MOVE    OBJ_EVENT_GFX_BRENDAN_FIELD_MOVE
    #define OBJ_EVENT_GFX_MAY3_FISHING       OBJ_EVENT_GFX_BRENDAN_FISHING
    #define OBJ_EVENT_GFX_MAY3_WATERING      OBJ_EVENT_GFX_BRENDAN_WATERING 
which will give define any states you are missing as the default sprite.       
