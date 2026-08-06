``` 
script_name("SF Integration")
script_version("0.8")
script_version_number(8)
script_author("FYP")
script_description("Integrate MoonLoader with SAMPFUNCS")
script_properties('work-in-pause')

require "lib.sampfuncs"
require "lib.moonloader"
local vkeys = require 'lib.vkeys'
local ffi = require "ffi"
local vector = require "vector3d"
local sampev = require('samp.events')
local imgui = require('mimgui')
local faicons = require("fAwesome6")
local encoding = require('encoding')

encoding.default = 'CP1251'

ffi.cdef[[
    int __stdcall VirtualProtect(void* address, size_t size, unsigned long prot, unsigned long* prev_prot);
    void* __stdcall VirtualAlloc(void* address, size_t size, unsigned long alloc_type, unsigned long prot);
    int __stdcall VirtualFree(void* address, size_t size, unsigned long free_type);

    typedef union color_t {
        struct { uint8_t a, b, g, r; } n_byte;
        uint32_t hex;
    } color_t;

    typedef struct Bone {
        ImVec2 pos;
        bool status[1];
    } Bone;

    // Исправлена конвенция вызова __fastcall для 32-битного LuaJIT (ECX = ped, EDX = dummy)
    typedef void (__fastcall* getBonePosition_t)(void* ped, void* edx, int boneId, float* outPos, bool update);
]]

local Kernel32 = ffi.load("Kernel32.dll")
local memoryRead = memoryRead or readMemory
local getbonePosition = ffi.cast("getBonePosition_t", 0x5E4280)

local installHeavyFistHooks, removeHeavyFistHooks
local hfist_enabled = true
local ccapt_active = false
local pissing_active = false
local fontSize = {}

local CFG = {}
CFG.HEAVYFIST_NOSCROLL_HOOK_FN_ADDRESS_INDEX = 19
CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE = 8
CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_INDEX = 34
CFG.HEAVYFIST_NOSCROLL_HOOK_JUMP_BACK_ADDRESS_INDEX = CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_INDEX + CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE + 1
CFG.HEAVYFIST_NOSCROLL_HOOK_DATA = "\x50\x53\x51\x52\x56\x57\x66\x9c\x01\xf0\x05\x80\x01\x00\x00\x66\x55\x50\xe8\x01\x01\x01\x01\x83\xc4\x06\x66\x9d\x5f\x5e\x5a\x59\x5b\x58" .. ("\x01"):rep(CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE) .. "\xe9\x01\x01\x01\x01"

do
  local hook_installed = false
  local hook_info = {
    helper_address = nil,
    original_data = nil,
    hooker = nil
  }

  local prev_mode = 0
  local function camera_translation_hook(_, mode)
    if not hfist_enabled or not ccapt_active then
      prev_mode = mode
      return
    end

    if (prev_mode == 53 and mode ~= 53) or (mode == 53 and isKeyDown(vkeys.VK_RBUTTON)) then
        local ped_ptr = ffi.cast("uint32_t*", 0xB6F5F0)
        if ped_ptr == nil or ped_ptr[0] == 0 then
          prev_mode = mode
          return
        end

        local ped = ped_ptr[0]
        local weapon_data_ptr = ffi.cast("uint32_t*", ped + 0x480)
        if weapon_data_ptr == nil or weapon_data_ptr[0] == 0 then
          prev_mode = mode
          return
        end

        local weapon_data = weapon_data_ptr[0]

        lua_thread.create(function()
          wait(40)
          if weapon_data ~= 0 then
            ffi.cast("bool*", weapon_data + 0x84)[0] = true
            wait(15)
            ffi.cast("bool*", weapon_data + 0x84)[0] = false
          end
        end)
    end
    prev_mode = mode
  end

  installHeavyFistHooks = function()
    if hook_installed then return end

    jit.off(camera_translation_hook)
    hook_info.helper_address = Kernel32.VirtualAlloc(nil, #CFG.HEAVYFIST_NOSCROLL_HOOK_DATA, 0x00001000, 0x40)
    ffi.copy(hook_info.helper_address, CFG.HEAVYFIST_NOSCROLL_HOOK_DATA)
    local helper_address_number = tonumber(ffi.cast("uintptr_t", hook_info.helper_address))
    hook_info.original_data = ffi.new("uint8_t[?]", CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE)
    ffi.copy(hook_info.original_data, ffi.cast("const void*", 0x51565C), CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE)
    
    -- Исправлено: замена ffi.cast на ffi.callback
    hook_info.hooker = ffi.callback("void(__cdecl*)(unsigned long, unsigned short)", camera_translation_hook)
    local hooker_number = tonumber(ffi.cast("uintptr_t", hook_info.hooker))
    
    ffi.cast("uint32_t*", helper_address_number + CFG.HEAVYFIST_NOSCROLL_HOOK_FN_ADDRESS_INDEX)[0] = hooker_number - (helper_address_number + CFG.HEAVYFIST_NOSCROLL_HOOK_FN_ADDRESS_INDEX - 1) - 5
    ffi.cast("uint32_t*", helper_address_number + CFG.HEAVYFIST_NOSCROLL_HOOK_JUMP_BACK_ADDRESS_INDEX)[0] = (0x51565C + CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE) - (helper_address_number + CFG.HEAVYFIST_NOSCROLL_HOOK_JUMP_BACK_ADDRESS_INDEX - 1) - 5
    ffi.copy(ffi.cast("void*", helper_address_number + CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_INDEX), ffi.cast("const void*", 0x51565C), CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE)
    
    local old_prot = ffi.new("unsigned long[1]")
    Kernel32.VirtualProtect(ffi.cast("void*", 0x51565C), CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE, 0x40, old_prot)
    ffi.fill(ffi.cast("void*", 0x51565C), CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE, 0x90)
    ffi.cast("uint8_t*", 0x51565C)[0] = 0xE9
    ffi.cast("uint32_t*", 0x51565C + 1)[0] = helper_address_number - 0x51565C - 5
    Kernel32.VirtualProtect(ffi.cast("void*", 0x51565C), CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE, old_prot[0], old_prot)

    hook_installed = true
  end

  removeHeavyFistHooks = function()
    if not hook_installed then return end

    local old_prot = ffi.new("unsigned long[1]")
    Kernel32.VirtualProtect(ffi.cast("void*", 0x51565C), CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE, 0x40, old_prot)
    ffi.copy(ffi.cast("void*", 0x51565C), hook_info.original_data, CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE)
    Kernel32.VirtualProtect(ffi.cast("void*", 0x51565C), CFG.HEAVYFIST_NOSCROLL_HOOK_ORIGINAL_SIZE, old_prot[0], old_prot)
    Kernel32.VirtualFree(hook_info.helper_address, #CFG.HEAVYFIST_NOSCROLL_HOOK_DATA, 0x00004000)
    
    if hook_info.hooker then 
      hook_info.hooker:free() 
      hook_info.hooker = nil
    end

    hook_installed = false
  end
end

local mimgui = {} do
	mimgui.font_t = (function()
		local this = {}
		local __mode

		local function constructor(base, size, config, ranges, text)
			local builder = imgui.ImFontGlyphRangesBuilder()
			local range = imgui.ImVector_ImWchar()
			
			for i, r in ipairs(ranges) do
				builder:AddRanges(r)
			end
			if type(text) == "string" then
				builder:AddText(text)
			elseif type(text) == "table" then
				builder:AddText(table.concat(text, ""))
			end
			builder:BuildRanges(range)

			local fonts = imgui.GetIO().Fonts
			return fonts[__mode](fonts, base, size, config, range[0].Data)
		end

		local function determinant(_, mode)
			__mode = mode
			return constructor
		end

		return setmetatable(this, { __index = determinant })
	end)()

	mimgui.frame_t = (function()
		local this = { frames = {} }
		local metatable = { __index = {} }

		local WM_KEYDOWN = 0x0100
		local WM_KEYUP = 0x0101
		local VK_ESCAPE = 0x1B

		function metatable.__index:condition() return self.status and self.status[0] end
		function metatable.__index:draw() return self._draw end
		function metatable.__index:isActive() return self._render end
		function metatable.__index:unsubscribe() return self:Unsubscribe() end

		function metatable.__index:switch(status)
			if type(status) == "boolean" then
				self.status[0] = status
			else
				self.status[0] = not self.status[0]
			end
			return self.status[0]
		end

		function metatable:__newindex(key, value)
			if key == "draw" then
				if type(value) ~= "function" then return end
				rawset(self, "Condition", function() return self:condition() end)
				rawset(self, "_before", self.before)
				rawset(self, "_draw", value)
			else
				rawset(self, key, value)
			end
		end

		function this:insert(data)
			local frame = imgui.OnFrame(function() return false end, function() end)
			data.status = data.status or imgui.new.bool(false)
			data.weight = data.weight or 1

			for key, value in pairs(data) do
				if not frame[key] then frame[key] = value end
			end

			setmetatable(frame, metatable)
			table.insert(self.frames, frame)
			return frame
		end

		function this:close(status)
			local weight = -1
			for index, frame in ipairs(self.frames) do
				if frame.status[0] and frame.weight ~= 0 and frame.weight > weight then
					weight = frame.weight
				end
			end
			if weight ~= -1 and status then return true, 0 end
			for index, frame in ipairs(self.frames) do
				if frame.status[0] and frame.weight == weight then
					frame.status[0] = false
				end
			end
			return weight ~= -1, 1
		end

		addEventHandler("onWindowMessage", function(message, wparameters, lparameters)
			local down = message == WM_KEYDOWN
			if down or message == WM_KEYUP then
				if wparameters == VK_ESCAPE and this:close(down) then
					consumeWindowMessage(true, false)
				end
			end
		end)

		return setmetatable(this, { __call = this.insert })
	end)()

	mimgui.color_t = (function()
		local this = {}
		ffi.metatype("color_t", { __index = this })

		local function constructor(_, color)
			local t = ffi.new("color_t")
			t.hex = color
			return t
		end

		function this:represent_as_percent()
			return self.n_byte.r / 0xFF, self.n_byte.g / 0xFF, self.n_byte.b / 0xFF, self.n_byte.a / 0xFF
		end

		return setmetatable(this, { __call = constructor })
	end)()

	mimgui.style_t = (function()
		local this = {}
		local base = {
			static = {
				{ key = imgui.Col.ChildBg, value = { 0.12, -0.50 } },
				{ key = imgui.Col.FrameBg, value = { 0.20, 0.20 } },
				{ key = imgui.Col.FrameBgHovered, value = { 0.30, 0.20 } },
				{ key = imgui.Col.FrameBgActive, value = { 0.45, 0.30 } },
				{ key = imgui.Col.WindowBg, value = { 0.00, 0.00 } },
				{ key = imgui.Col.PopupBg, value = { 0.08, 0.94 } },
				{ key = imgui.Col.Border, value = { 0.43, 0.50 } },
				{ key = imgui.Col.BorderShadow, value = { 0.00, 0.00 } },
				{ key = imgui.Col.TitleBg, value = { 0.04, 1.00 } },
				{ key = imgui.Col.TitleBgActive, value = { 0.16, 1.00 } },
				{ key = imgui.Col.TitleBgCollapsed, value = { 0.00, 0.60 } },
				{ key = imgui.Col.MenuBarBg, value = { 0.14, 1.00 } },
				{ key = imgui.Col.ScrollbarBg, value = { 0.02, 0.53 } },
				{ key = imgui.Col.ScrollbarGrab, value = { 0.31, 1.00 } },
				{ key = imgui.Col.ScrollbarGrabHovered, value = { 0.41, 1.00 } },
				{ key = imgui.Col.ScrollbarGrabActive, value = { 0.51, 1.00 } },
				{ key = imgui.Col.ResizeGrip, value = { 0.13, 0.40 } },
				{ key = imgui.Col.ResizeGripHovered, value = { 0.13, 0.60 } },
				{ key = imgui.Col.ResizeGripActive, value = { 0.13, 0.80 } },
				{ key = imgui.Col.PlotLines, value = { 0.61, 1.00 } },
				{ key = imgui.Col.PlotLinesHovered, value = { 1.00, 1.00 } },
				{ key = imgui.Col.PlotHistogram, value = { 0.90, 1.00 } },
				{ key = imgui.Col.PlotHistogramHovered, value = { 1.00, 1.00 } },
				{ key = imgui.Col.TextSelectedBg, value = { 0.26, 0.35 } }
			},
			colored = {
				{ key = imgui.Col.Button, value = 0.00 },
				{ key = imgui.Col.ButtonHovered, value = 0.10 },
				{ key = imgui.Col.ButtonActive, value = 0.15 },
				{ key = imgui.Col.Header, value = 0.00 },
				{ key = imgui.Col.HeaderHovered, value = 0.10 },
				{ key = imgui.Col.HeaderActive, value = 0.15 },
				{ key = imgui.Col.Separator, value = 0.00 },
				{ key = imgui.Col.SeparatorHovered, value = 0.10 },
				{ key = imgui.Col.SeparatorActive, value = 0.15 },
				{ key = imgui.Col.SliderGrab, value = 0.00 },
				{ key = imgui.Col.SliderGrabActive, value = 0.15 },
				{ key = imgui.Col.CheckMark, value = 0.00 }
			}
		}

		local function constructor(_, elements, infobar, text)
			return setmetatable({ elements = elements, infobar = infobar, text = text }, { __index = this })
		end

		function this:apply()
			imgui.SwitchContext()
			local style = imgui.GetStyle()
			local colors = style.Colors

			style.WindowBorderSize       = 0.0
			style.WindowRounding         = 10.0
			style.PopupBorderSize        = 0.0
			style.PopupRounding          = 10.0
			style.ChildRounding          = 10.0
			style.WindowTitleAlign       = imgui.ImVec2(0.5, 0.5)
			style.FrameRounding          = 7.0
			style.ItemSpacing            = imgui.ImVec2(10, 5)
			style.ScrollbarSize          = 10.0
			style.ScrollbarRounding      = 2.0
			style.GrabMinSize            = 5.0
			style.GrabRounding           = 10.0
			style.WindowPadding          = imgui.ImVec2(10, 10)
			style.FramePadding           = imgui.ImVec2(5, 0)
			style.DisplayWindowPadding   = imgui.ImVec2(27, 27)
			style.DisplaySafeAreaPadding = imgui.ImVec2(5, 5)
			style.ButtonTextAlign        = imgui.ImVec2(0.5, 0.5)
			style.IndentSpacing          = 10.0
			style.Alpha                  = 1.0

			local colored = { self.elements:represent_as_percent() }
			local static = { self.infobar:represent_as_percent() }
			local text = { self.text:represent_as_percent() }

			for i, v in ipairs(base.colored) do
				colors[v.key] = imgui.ImVec4(colored[1] + v.value, colored[2] + v.value, colored[3] + v.value, 1 - v.value)
			end

			for i, v in ipairs(base.static) do
				colors[v.key] = imgui.ImVec4(
					static[1] + v.value[1] * (static[1] > 0.5 and -1 or 1),
					static[2] + v.value[1] * (static[2] > 0.5 and -1 or 1),
					static[3] + v.value[1] * (static[3] > 0.5 and -1 or 1),
					static[4] + v.value[2]
				)
			end

			colors[imgui.Col.Text] = imgui.ImVec4(text[1], text[2], text[3], 1)
			colors[imgui.Col.TextDisabled] = imgui.ImVec4(
				text[1] + (text[1] > 0.5 and -0.3 or 0.3),
				text[2] + (text[2] > 0.5 and -0.3 or 0.3),
				text[3] + (text[3] > 0.5 and -0.3 or 0.3),
				text[4]
			)
		end

		return setmetatable(this, { __call = constructor })
	end)()

	mimgui.animation_t = (function()
		local this = {}
		local metatable = {}
		local ui = {}

		local function bringVec4To(from, to, sclock, duration)
			local clock = os.clock() - sclock
			if clock >= 0 and clock <= duration then
				local k = clock / (duration / 100)
				return imgui.ImVec4 (
					from.x + (k * (to.x - from.x) / 100),
					from.y + (k * (to.y - from.y) / 100),
					from.z + (k * (to.z - from.z) / 100),
					from.w + (k * (to.w - from.w) / 100)
				), true
			end
			return (clock > duration) and to or from, false
		end

		function this:init(element, default, hovered, active, duration)
			local t = {}
			local m = {}

			t.__element = element
			t.__duration = duration or 0.4
			t.__colors = { default = default, hovered = hovered, active = active }

			function m:__call(str_id, ...)
				local result, color, status, index

				if self[str_id].clock then
					color, status = bringVec4To(self[str_id].from, self[str_id].to, self[str_id].clock, self.__duration)
					if not status then self[str_id].clock = false end
				else
					color = imgui.GetStyle().Colors[self[str_id].index]
				end

				imgui.PushStyleColor(self.__colors.default, color)
				imgui.PushStyleColor(self.__colors.hovered, color)
				imgui.PushStyleColor(self.__colors.active, color)
				result = imgui[self.__element](str_id, ...)
				imgui.PopStyleColor(3)

				if imgui.IsItemActive() then index = self.__colors.active
				elseif imgui.IsItemHovered() then index = self.__colors.hovered
				else index = self.__colors.default end

				if self[str_id].index ~= index then
					self[str_id] = {
						index = index,
						clock = os.clock(),
						from = imgui.GetStyle().Colors[self[str_id].index],
						to = imgui.GetStyle().Colors[index]
					}
				end

				return result
			end

			function m:__index(k)
				self[k] = { index = self.__colors.default }
				return self[k]
			end

			ui[element] = setmetatable(t, m)
		end

		function metatable:__index(element) return ui[element] end
		metatable.__call = this.init
		return setmetatable(this, metatable)
	end)()

	mimgui.animation_scroll = (function()
		local this = {}
		local flags = imgui.HoveredFlags.AnyWindow
		local ui = setmetatable({}, { __index = function(t, k) t[k] = {}; return t[k] end })

		function this:call(str_id, step, duration, flag)
			local scroll = imgui.GetScrollY()
			local el = ui[str_id]
			flag = flag or flags
		
			if imgui.IsWindowHovered(flag) and imgui.IsMouseDown(0) then el.sclock = false end

			if el.sclock then
				if os.clock() - el.sclock <= duration then
					local k = (os.clock() - el.sclock) / duration
					local n = el.sposition + (el.tposition - el.sposition) * (k * (2 - k))

					if n < 0 then n = 0; el.sclock = false
					elseif n > imgui.GetScrollMaxY() then n = imgui.GetScrollMaxY(); el.sclock = false end

					imgui.SetScrollY(math.floor(n))
				else
					el.sclock = false
					imgui.SetScrollY(el.tposition)
				end
			end

			local wheel = imgui.GetIO().MouseWheel
			if wheel ~= 0 and imgui.IsWindowHovered(flag) then
				local offset = -wheel * step
				if el.sclock then
					el.sclock = os.clock()
					el.sposition = scroll
					if el.sposition < el.tposition and offset > 0 then el.tposition = el.tposition + offset
					elseif el.sposition > el.tposition and offset < 0 then el.tposition = el.tposition + offset
					else el.tposition = scroll + offset end
				else
					el.sclock = os.clock()
					el.sposition = scroll
					el.tposition = scroll + offset
				end
			end
			return wheel ~= 0, imgui.GetScrollY(), imgui.GetScrollMaxY()
		end

		return setmetatable(this, { __call = this.call })
	end)()

	mimgui.hint = (function()
		local pool = {}
		return function(str_id, text)
			if imgui.IsItemHovered() then
				if not pool[str_id] then pool[str_id] = os.clock() end
				if os.clock() - pool[str_id] > 0.3 then imgui.SetTooltip(text) end
			elseif pool[str_id] then
				pool[str_id] = nil
			end
		end
	end)()
end

function imgui.NoAlphaButton(str_id, size)
	local color = imgui.ImVec4(0, 0, 0, 0)
	imgui.PushStyleColor(imgui.Col.Button, color)
	imgui.PushStyleColor(imgui.Col.ButtonActive, color)
	imgui.PushStyleColor(imgui.Col.ButtonHovered, color)
	local result = imgui.Button(str_id, size)
	imgui.PopStyleColor(3)
	return result
end

local stun_anims = {
    'DAM_armL_frmBK', 'DAM_armL_frmFT', 'DAM_armL_frmLT', 'DAM_armR_frmBK', 'DAM_armR_frmFT', 'DAM_armR_frmRT',
    'DAM_LegL_frmBK', 'DAM_LegL_frmFT', 'DAM_LegL_frmLT', 'DAM_LegR_frmBK', 'DAM_LegR_frmFT', 'DAM_LegR_frmRT',
    'DAM_stomach_frmBK', 'DAM_stomach_frmFT', 'DAM_stomach_frmLT', 'DAM_stomach_frmRT'
}

local skinToGang = {
    [114] = 1, [115] = 1, [116] = 1,
    [105] = 2, [106] = 2, [107] = 2, [269] = 2, [270] = 2, [271] = 2,
    [102] = 3, [103] = 3, [104] = 3, [195] = 3,
    [108] = 4, [109] = 4, [110] = 4,
    [173] = 5, [174] = 5, [175] = 5,
    [117] = 6, [118] = 6, [120] = 6,
    [121] = 7, [122] = 7, [123] = 7,
    [111] = 8, [112] = 8, [113] = 8, [124] = 8, [125] = 8, [126] = 8, [127] = 8
}

local lastTargetHandle = -1
local killDelayTimer = 0

local showOwnKeys = false
TAG = { TYPE_INFO = 1, TYPE_DEBUG = 2, TYPE_ERROR = 3, TYPE_WARN = 4, TYPE_SYSTEM = 5, TYPE_FATAL = 6, TYPE_EXCEPTION = 7 }
logDebugMessages = false
COLOR_MSG       = 0xC0C0C0
COLOR_SCRIPTMSG = 0x7DD156
COLOR_SENDER    = 0xE0E0E0

local sW, sH = 0, 0
local KEYCAP = {}

local mode = ffi.new("int[1]", 0)

local data = setmetatable({}, {
	__index = function(t, b)
		t[b] = setmetatable({}, {
			__index = function(t, n)
				t[n] = setmetatable({}, {
					__index = function(t, k)
						t[k] = ffi.new(n .. "[1]", 0)
						return t[k]
					end
				})
				return t[n]
			end
		})
		return t[b]
	end
})

local bones = ffi.new("Bone[6]") do
	bones[0].pos.x, bones[0].pos.y = 67, 10
	bones[1].pos.x, bones[1].pos.y = 67, 60
	bones[2].pos.x, bones[2].pos.y = 25, 55
	bones[3].pos.x, bones[3].pos.y = 110, 55
	bones[4].pos.x, bones[4].pos.y = 47, 120
	bones[5].pos.x, bones[5].pos.y = 87, 120
end

local window = (function()
	local this = mimgui.frame_t {
		flags = imgui.WindowFlags.NoCollapse + imgui.WindowFlags.NoTitleBar + imgui.WindowFlags.AlwaysAutoResize
	}

	local function draw_bool(size, str_id, name, set, key)
		imgui.SetNextWindowBgAlpha(0.75)
		imgui.BeginChild(str_id .. name, imgui.ImVec2(size, 25))
			imgui.SetCursorPos(imgui.ImVec2(5, 5))
			mimgui.animation_t.Checkbox(name, data[set].bool[key])
		imgui.EndChild()
	end

	local function draw_float(size, str_id, name, set, key, format)
		imgui.SetNextWindowBgAlpha(0.75)
		imgui.BeginChild(str_id .. name, imgui.ImVec2(size, 25))
			imgui.SetCursorPos(imgui.ImVec2(5, 5))
			imgui.PushItemWidth(125)
			mimgui.animation_t.SliderFloat(name, data[set].float[key], 0, 100, format)
		imgui.EndChild()
	end

	function this:draw()
		imgui.Begin("##window", self.status, self.flags)
			imgui.SetCursorPos(imgui.ImVec2(15, 25))
            if fontSize and fontSize.i32 then
			    imgui.PushFont(fontSize.i32)
			    imgui.Text(faicons("crosshairs"))
			    imgui.PopFont()
            else
                imgui.Text("+")
            end

			imgui.SetCursorPos(imgui.ImVec2(55, 10))
			imgui.BeginGroup()
				imgui.PushStyleVarVec2(imgui.StyleVar.ItemSpacing, imgui.ImVec2(0, 0))
                if fontSize and fontSize.b18 then imgui.PushFont(fontSize.b18) end
				imgui.Text("AimHelper SRP")
                if fontSize and fontSize.b18 then imgui.PopFont() end
				imgui.PopStyleVar(1)
				imgui.TextDisabled("build 1.0")
			imgui.EndGroup()

			local size = imgui.GetWindowSize()
			imgui.SameLine(size.x - 30)
			if mimgui.animation_t.NoAlphaButton(faicons("xmark"), imgui.ImVec2(18, 18)) then
				self:switch()
			end

			imgui.Spacing()

			imgui.BeginGroup()
				imgui.BeginChild("##mode", imgui.ImVec2(150, 105))
					imgui.SetCursorPos(imgui.ImVec2(10, 10))
					imgui.BeginGroup()
						imgui.SetNextWindowBgAlpha(0.75)
						imgui.BeginChild("##mode__smooth", imgui.ImVec2(130, 25))
							imgui.SetCursorPos(imgui.ImVec2(5, 5))
							mimgui.animation_t.RadioButtonIntPtr("Smooth", mode, 0)
						imgui.EndChild()

						imgui.SetNextWindowBgAlpha(0.75)
						imgui.BeginChild("##mode__silent", imgui.ImVec2(130, 25))
							imgui.SetCursorPos(imgui.ImVec2(5, 5))
							mimgui.animation_t.RadioButtonIntPtr("Silent", mode, 1)
						imgui.EndChild()

						imgui.SetNextWindowBgAlpha(0.75)
						imgui.BeginChild("##mode__nospread", imgui.ImVec2(130, 25))
							imgui.SetCursorPos(imgui.ImVec2(5, 5))
							mimgui.animation_t.RadioButtonIntPtr("NoSpread", mode, 2)
						imgui.EndChild()
					imgui.EndGroup()
				imgui.EndChild()

				if mode[0] < 2 then
					imgui.Spacing()
					imgui.BeginChild("##bones", imgui.ImVec2(150, 185 + (mode[0] == 0 and 10 or 0)))
						if SKIN_TEXTURE then
							imgui.SetCursorPos(imgui.ImVec2(5, 5))
							local p = imgui.GetCursorScreenPos()
							local dl = imgui.GetWindowDrawList()
							dl:AddImage(SKIN_TEXTURE, p, imgui.ImVec2(p.x + 140, p.y + 175), imgui.ImVec2(0, 0), imgui.ImVec2(1, 1), 0xAA000000)
						end

						for i = 0, 5 do
							imgui.SetCursorPos(bones[i].pos)
							mimgui.animation_t.Checkbox("##" .. i, bones[i].status)
						end
					imgui.EndChild()
				end
			imgui.EndGroup()

			imgui.SameLine()

			if mode[0] == 0 then
				imgui.SetNextWindowBgAlpha(0)
				imgui.BeginChild("##settings__smooth", imgui.ImVec2(250, 310))
					imgui.BeginChild("##settings__smooth__base", imgui.ImVec2(250, 310))
						imgui.SetCursorPos(imgui.ImVec2(10, 10))
						imgui.Text(faicons("gear") .. " Base settings")
						imgui.Spacing()

						imgui.SetCursorPosX(10)
						imgui.SetNextWindowBgAlpha(0)
						imgui.BeginChild("##settings__smooth__base__body", imgui.ImVec2(230, 270), nil, imgui.WindowFlags.NoScrollWithMouse)
							mimgui.animation_scroll("##settings__smooth__base__body__scroll", 50, 0.4)

							local str_id = "##settings__smooth__base"
							draw_float(230, str_id, "FOV", "smooth", "fov", "%.1f°")
							draw_float(230, str_id, "Smooth", "smooth", "smooth", "%.1f")
							
							draw_bool(230, str_id, "Enabled", "smooth", "status")
							draw_bool(230, str_id, "Dynamic FOV", "smooth", "dfov")
							draw_bool(230, str_id, "Aim on fire", "smooth", "aimonfire")
							draw_bool(230, str_id, "Aim on Y axis", "smooth", "aimony")
							draw_bool(230, str_id, "Nearest bone", "smooth", "nearest")
							draw_bool(230, str_id, "Model filter", "smooth", "mfilter")
							draw_bool(230, str_id, "Clist filter", "smooth", "cfilter")
							imgui.Spacing()
						imgui.EndChild()
					imgui.EndChild()
				imgui.EndChild()
			elseif mode[0] == 1 then
				imgui.SetNextWindowBgAlpha(0)
				imgui.BeginChild("##settings__silent", imgui.ImVec2(250, 300))
					imgui.BeginChild("##settings__silent__base", imgui.ImVec2(250, 160))
						imgui.SetCursorPos(imgui.ImVec2(10, 10))
						imgui.Text(faicons("gear") .. " Base settings")
						imgui.Spacing()

						imgui.SetCursorPosX(10)
						imgui.SetNextWindowBgAlpha(0)
						imgui.BeginChild("##settings__silent__base__body", imgui.ImVec2(230, 120), nil, imgui.WindowFlags.NoScrollWithMouse)
							mimgui.animation_scroll("##settings__silent_base__body__scroll", 50, 0.4)

							local str_id = "##settings__silent__base"
							draw_float(215, str_id, "FOV", "silent", "fov", "%.1f°")
							draw_float(215, str_id, "Chanse", "silent", "chanse", "%.0f%%")

							draw_bool(215, str_id, "Enabled", "silent", "status")
							draw_bool(215, str_id, "WallShot", "silent", "wallshot")
							draw_bool(215, str_id, "Dynamic FOV", "silent", "dfov")
							draw_bool(215, str_id, "Set rotation", "silent", "srot")
							draw_bool(215, str_id, "Set target", "silent", "star")
							draw_bool(215, str_id, "Model filter", "silent", "mfilter")
							draw_bool(215, str_id, "Clist filter", "silent", "cfilter")
							imgui.Spacing()
						imgui.EndChild()
					imgui.EndChild()

					imgui.Spacing()

					imgui.BeginChild("##settings__silent__collision", imgui.ImVec2(250, 130))
						imgui.SetCursorPos(imgui.ImVec2(10, 10))
						imgui.BeginGroup()
							imgui.Text(faicons("ban") .. " Collision")
							imgui.Spacing()

							local str_id = "##settings__silent__col"
							draw_bool(230, str_id, "Vehicle", "silent", "cveh")
							draw_bool(230, str_id, "Building", "silent", "cbld")
							draw_bool(230, str_id, "Objects", "silent", "cobj")
						imgui.EndGroup()
					imgui.EndChild()
				imgui.EndChild()
			elseif mode[0] == 2 then
				imgui.BeginChild("##settings__nospread", imgui.ImVec2(250, 100))
					imgui.SetCursorPos(imgui.ImVec2(10, 10))
					imgui.BeginGroup()
						imgui.Text(faicons("gear") .. " Base settings")
						imgui.Spacing()

						local str_id = "##settings__nospread"
						draw_bool(230, str_id, "Enabled", "nospread", "status")
						draw_float(230, str_id, "Percent", "nospread", "percent", "%.0f%%")
					imgui.EndGroup()
				imgui.EndChild()
			end
		imgui.End()
	end

	return this
end)()

function fix(angle)
    if angle > math.pi then angle = angle - (math.pi * 2)
    elseif angle < -math.pi then angle = angle + (math.pi * 2) end
    return angle
end

local function isSameSkinGroup(skin1, skin2)
    if skin1 == skin2 then return true end
    local g1 = skinToGang[skin1]
    local g2 = skinToGang[skin2]
    return g1 ~= nil and g1 == g2
end

function getBodyPartCoordinates(id, handle)
    if doesCharExist(handle) and not isCharDead(handle) then
        local ptr = getCharPointer(handle)
        if ptr ~= 0 and ptr ~= nil then
            local pos = ffi.new("float[3]")
            local status, _ = pcall(function()
                -- Исправлен порядок аргументов: (ptr, nil, id, pos, true)
                getbonePosition(ffi.cast("void*", ptr), nil, id, pos, true)
            end)
            if status and pos[0] == pos[0] then
                return true, vector(pos[0], pos[1], pos[2])
            end
        end
    end
    return false
end

function GetNearestBone(handle)
    if not doesCharExist(handle) or isCharDead(handle) then return 3 end
    local maxDist = 20000    
    local nearestBone = -1
    local bone = {42, 52, 23, 33, 3, 22, 32, 8}
    local crosshairPos = {convertGameScreenCoordsToWindowScreenCoords(339.1, 179.1)}
    for n = 1, #bone do
        local res, bonePosVec = getBodyPartCoordinates(bone[n], handle)
        if res and bonePosVec then
            local enPos = {convert3DCoordsToScreen(bonePosVec.x, bonePosVec.y, bonePosVec.z)}
            if enPos[1] and enPos[2] then
                local distance = math.sqrt(((enPos[1] - crosshairPos[1])^2 + (enPos[2] - crosshairPos[2])^2))
                if distance < maxDist then
                    nearestBone = bone[n]
                    maxDist = distance
                end
            end
        end
    end
    return nearestBone == -1 and 3 or nearestBone
end

function GetAimbotBodyPartCoords(id, handle)
    local res, vec = getBodyPartCoordinates(id, handle)
    if res and vec then
        return vec.x, vec.y, vec.z
    end
    return 0, 0, 0
end

function CheckStuned()
    for k, v in pairs(stun_anims) do
        if isCharPlayingAnim(PLAYER_PED, v) then return false end
    end
    return true
end

function GetNearestPed(fov)
    local max3DDistance = 35.0
    local minCrosshairDist = fov
    local nearestPED = -1
    if not doesCharExist(PLAYER_PED) then return -1 end
    local mySkin = getCharModel(PLAYER_PED)
    
    for i = 0, sampGetMaxPlayerId(true) do
        if sampIsPlayerConnected(i) then
            local find, handle = sampGetCharHandleBySampPlayerId(i)
            if find and doesCharExist(handle) and isCharOnScreen(handle) and not isCharDead(handle) then
                local targetSkin = getCharModel(handle)
                local filterModel = (mode[0] == 0 and data["smooth"].bool["mfilter"][0]) or (mode[0] == 1 and data["silent"].bool["mfilter"][0])
                if not (filterModel and isSameSkinGroup(mySkin, targetSkin)) then
                    local enX, enY, enZ = GetAimbotBodyPartCoords(GetNearestBone(handle), handle)
                    if enX ~= 0 and enY ~= 0 and enZ ~= 0 then
                        local myPosX, myPosY, myPosZ = getCharCoordinates(PLAYER_PED)
                        local distToPlayer = math.sqrt((enX - myPosX)^2 + (enY - myPosY)^2 + (enZ - myPosZ)^2)
                        
                        if distToPlayer <= max3DDistance then
                            local myX, myY, myZ = getActiveCameraCoordinates()
                            local v = {myX - enX, myY - enY, myZ - enZ}
                            local heightDiff = math.abs(myZ - enZ)
                            local adjustedFov = fov * (1 + heightDiff / 10)
                            local coefficentZ = isWidescreenOnInOptions() and 0.0778 or 0.103
                            
                            local angle = {
                                (math.atan2(v[2], v[1]) + 0.04253),
                                (math.atan2((math.sqrt((math.pow(v[1], 2) + math.pow(v[2], 2)))), v[3]) - math.pi / 2 - coefficentZ)
                            }
                            local memVal1 = readMemory(0xB6F258, 4, false)
                            local memVal2 = readMemory(0xB6F248, 4, false)
                            if memVal1 and memVal2 then
                                local view = {fix(representIntAsFloat(memVal1)), fix(representIntAsFloat(memVal2))}
                                local distance = math.sqrt((math.pow(fix(angle[1] - view[1]), 2) + math.pow(fix(angle[2] - view[2]), 2))) * 57.2957795131
                                
                                if distance <= adjustedFov and distance < minCrosshairDist then
                                    minCrosshairDist = distance
                                    nearestPED = handle
                                end
                            end
                        end
                    end
                end
            end
        end
    end
    return nearestPED
end

function No_false_aim(targetHandle)
    local now = os.clock()
    if lastTargetHandle ~= -1 and (not doesCharExist(lastTargetHandle) or isCharDead(lastTargetHandle)) then
        killDelayTimer = now + 0.4
        lastTargetHandle = -1
        return false
    end
    if now < killDelayTimer then return false end
    if targetHandle ~= -1 and lastTargetHandle ~= -1 and targetHandle ~= lastTargetHandle then
        killDelayTimer = now + 0.3
        lastTargetHandle = targetHandle
        return false
    end
    if targetHandle ~= -1 then lastTargetHandle = targetHandle end
    return true
end

function smooth_aimbot()
    if not ccapt_active then return end
    local isSmoothActive = (mode[0] == 0) and data["smooth"].bool["status"][0]
    if isSmoothActive and isKeyDown(vkeys.VK_RBUTTON) then
        local isShooting = isKeyDown(vkeys.VK_LBUTTON)
        local aimOnFire = data["smooth"].bool["aimonfire"][0]

        local fovVal = data["smooth"].float["fov"][0]
        local handle = GetNearestPed(fovVal)

        if not No_false_aim(handle) then return end

        if handle ~= -1 then
            local _, myID = sampGetPlayerIdByCharHandle(PLAYER_PED)
            local result, playerID = sampGetPlayerIdByCharHandle(handle)
            if result then
                if data["smooth"].bool["cfilter"][0] and sampGetPlayerColor(myID) == sampGetPlayerColor(playerID) then return end

                local myX, myY, myZ = getActiveCameraCoordinates()
                local enX, enY, enZ = GetAimbotBodyPartCoords(GetNearestBone(handle), handle)

                if enX == 0 and enY == 0 and enZ == 0 then return end

                local v = {myX - enX, myY - enY, myZ - enZ}
                local coefficentZ = isWidescreenOnInOptions() and 0.0778 or 0.103

                local angle = {
                    (math.atan2(v[2], v[1]) + 0.04253),
                    (math.atan2((math.sqrt((math.pow(v[1], 2) + math.pow(v[2], 2)))), v[3]) - math.pi / 2 - coefficentZ)
                }

                local mem1 = readMemory(0xB6F258, 4, false)
                local mem2 = readMemory(0xB6F248, 4, false)
                if not mem1 or not mem2 then return end

                local view = {
                    fix(representIntAsFloat(mem1)),
                    fix(representIntAsFloat(mem2))
                }

                local difference = {
                    fix(angle[1] - view[1]),
                    fix(angle[2] - view[2])
                }

                local smoothFactor = data["smooth"].float["smooth"][0]
                if aimOnFire and not isShooting then
                    smoothFactor = smoothFactor * 3.5
                end

                local aimY = data["smooth"].bool["aimony"][0]
                
                if smoothFactor <= 1.0 then
                    setCameraPositionUnfixed(view[2] + (aimY and difference[2] or 0), view[1] + difference[1])
                else
                    local sm = {difference[1] / smoothFactor, difference[2] / smoothFactor}
                    setCameraPositionUnfixed(view[2] + (aimY and sm[2] or 0), view[1] + sm[1])
                end
            end
        end
    else
        lastTargetHandle = -1
        killDelayTimer = 0
    end
end

imgui.OnInitialize(function()
    sW, sH = getScreenResolution()
    local fontPath = getFolderPath(0x14) .. "\\trebucbd.ttf"
    fontSize = {}
    imgui.GetIO().Fonts:Clear()

    local config = imgui.ImFontConfig()
    config.MergeMode = true
    config.PixelSnapH = true

    if doesFileExist(fontPath) then
        fontSize.b15 = mimgui.font_t.AddFontFromFileTTF(fontPath, 15, nil, { imgui.GetIO().Fonts:GetGlyphRangesCyrillic() }, "‚„…†‡€‰‹‘’“”•–-™›№°")
        fontSize.b18 = mimgui.font_t.AddFontFromFileTTF(fontPath, 18, nil, { imgui.GetIO().Fonts:GetGlyphRangesCyrillic() }, "‚„…†‡€‰‹‘’“”•–-™›№")
    end

    fontSize.i15 = mimgui.font_t.AddFontFromMemoryCompressedBase85TTF(faicons.get_font_data_base85("solid"), 15, config, {}, {
        faicons("xmark"), faicons("gear"), faicons("ban")
    })

    fontSize.i32 = mimgui.font_t.AddFontFromMemoryCompressedBase85TTF(faicons.get_font_data_base85("solid"), 32, config, {}, {
        faicons("crosshairs")
    })

    mimgui.animation_t("Button", imgui.Col.Button, imgui.Col.ButtonHovered, imgui.Col.ButtonActive, 0.4)
    mimgui.animation_t("NoAlphaButton", imgui.Col.Text, imgui.Col.TextDisabled, imgui.Col.Text, 0.4)
    mimgui.animation_t("RadioButtonIntPtr", imgui.Col.FrameBg, imgui.Col.FrameBgHovered, imgui.Col.FrameBgActive, 0.4)
    mimgui.animation_t("SliderFloat", imgui.Col.FrameBg, imgui.Col.FrameBgHovered, imgui.Col.FrameBgActive, 0.4)
    mimgui.animation_t("Checkbox", imgui.Col.FrameBg, imgui.Col.FrameBgHovered, imgui.Col.FrameBgActive, 0.4)

    mimgui.style_t(mimgui.color_t(0x8A95A4FF), mimgui.color_t(0x121212E0), mimgui.color_t(0xFFFFFFFF)):apply()
end)

local function bringVec4To(from, dest, start_time, duration)
    local timer = os.clock() - start_time
    if timer >= 0.00 and timer <= duration then
        local count = timer / (duration / 100)
        return imgui.ImVec4(
            from.x + (count * (dest.x - from.x) / 100),
            from.y + (count * (dest.y - from.y) / 100),
            from.z + (count * (dest.z - from.z) / 100),
            from.w + (count * (dest.w - from.w) / 100)
        ), true
    end
    return (timer > duration) and dest or from, false
end

function KeyCap(keyName, isPressed, size)
    local DL = imgui.GetWindowDrawList()
    local p = imgui.GetCursorScreenPos()
    local colors = {
        [true] = imgui.ImVec4(0.60, 0.60, 1.00, 1.00),
        [false] = imgui.ImVec4(0.60, 0.60, 1.00, 0.10)
    }

    if KEYCAP[keyName] == nil then
        KEYCAP[keyName] = { status = isPressed, color = colors[isPressed], timer = nil }
    end

    local K = KEYCAP[keyName]
    if isPressed ~= K.status then
        K.status = isPressed
        K.timer = os.clock()
    end

    local rounding = 3.0
    local A = imgui.ImVec2(p.x, p.y)
    local B = imgui.ImVec2(p.x + size.x, p.y + size.y)
    if K.timer ~= nil then
        K.color = bringVec4To(colors[not isPressed], colors[isPressed], K.timer, 0.1)
    end
    local ts = imgui.CalcTextSize(keyName)
    local text_pos = imgui.ImVec2(p.x + (size.x / 2) - (ts.x / 2), p.y + (size.y / 2) - (ts.y / 2))

    imgui.Dummy(size)
    DL:AddRectFilled(A, B, imgui.ColorConvertFloat4ToU32(K.color), rounding)
    DL:AddRect(A, B, imgui.ColorConvertFloat4ToU32(colors[true]), rounding, 0, 1)
    DL:AddText(text_pos, 0xFFFFFFFF, keyName)
end

local function getLocalKeys()
    local k = { ["onfoot"] = {}, ["vehicle"] = {} }
    if isCharInAnyCar(PLAYER_PED) then
        k["vehicle"]["W"] = isKeyDown(vkeys.VK_W) or nil
        k["vehicle"]["A"] = isKeyDown(vkeys.VK_A) or nil
        k["vehicle"]["S"] = isKeyDown(vkeys.VK_S) or nil
        k["vehicle"]["D"] = isKeyDown(vkeys.VK_D) or nil
        k["vehicle"]["Space"] = isKeyDown(vkeys.VK_SPACE) or nil
        k["vehicle"]["Ctrl"] = isKeyDown(vkeys.VK_LCONTROL) or isKeyDown(vkeys.VK_RCONTROL) or nil
        k["vehicle"]["Alt"] = isKeyDown(vkeys.VK_LMENU) or nil
        k["vehicle"]["H"] = isKeyDown(vkeys.VK_H) or nil
        k["vehicle"]["F"] = isKeyDown(vkeys.VK_F) or nil
        k["vehicle"]["Q"] = isKeyDown(vkeys.VK_Q) or nil
        k["vehicle"]["E"] = isKeyDown(vkeys.VK_E) or nil
        k["vehicle"]["Up"] = isKeyDown(vkeys.VK_UP) or nil
        k["vehicle"]["Down"] = isKeyDown(vkeys.VK_DOWN) or nil
    else
        k["onfoot"]["W"] = isKeyDown(vkeys.VK_W) or nil
        k["onfoot"]["A"] = isKeyDown(vkeys.VK_A) or nil
        k["onfoot"]["S"] = isKeyDown(vkeys.VK_S) or nil
        k["onfoot"]["D"] = isKeyDown(vkeys.VK_D) or nil
        k["onfoot"]["Shift"] = isKeyDown(vkeys.VK_LSHIFT) or isKeyDown(vkeys.VK_RSHIFT) or nil
        k["onfoot"]["Alt"] = isKeyDown(vkeys.VK_LMENU) or nil
        k["onfoot"]["Space"] = isKeyDown(vkeys.VK_SPACE) or nil
        k["onfoot"]["C"] = isKeyDown(vkeys.VK_C) or nil
        k["onfoot"]["F"] = isKeyDown(vkeys.VK_F) or nil
        k["onfoot"]["RKM"] = isKeyDown(vkeys.VK_RBUTTON) or nil
        k["onfoot"]["LKM"] = isKeyDown(vkeys.VK_LBUTTON) or nil
    end
    return k
end

imgui.OnFrame(
    function() return showOwnKeys and not isPauseMenuActive() end,
    function(self)
        self.HideCursor = true
        imgui.SetNextWindowPos(imgui.ImVec2(sW / 2, sH - 100), imgui.Cond.Always, imgui.ImVec2(0.5, 0.5))
        imgui.Begin("##KEYS", nil, imgui.WindowFlags.NoTitleBar + imgui.WindowFlags.AlwaysAutoResize)
            local activeKeys = getLocalKeys()
            local isVehicle = isCharInAnyCar(PLAYER_PED)
            local plState = isVehicle and "vehicle" or "onfoot"

            imgui.BeginGroup()
                imgui.SetCursorPosX(10 + 30 + 5)
                KeyCap("W", (activeKeys[plState]["W"] ~= nil), imgui.ImVec2(30, 30))
                KeyCap("A", (activeKeys[plState]["A"] ~= nil), imgui.ImVec2(30, 30)); imgui.SameLine()
                KeyCap("S", (activeKeys[plState]["S"] ~= nil), imgui.ImVec2(30, 30)); imgui.SameLine()
                KeyCap("D", (activeKeys[plState]["D"] ~= nil), imgui.ImVec2(30, 30))
            imgui.EndGroup()
            imgui.SameLine(nil, 20)

            if plState == "onfoot" then
                imgui.BeginGroup()
                    KeyCap("Shift", (activeKeys[plState]["Shift"] ~= nil), imgui.ImVec2(75, 30)); imgui.SameLine()
                    KeyCap("Alt", (activeKeys[plState]["Alt"] ~= nil), imgui.ImVec2(55, 30))
                    KeyCap("Space", (activeKeys[plState]["Space"] ~= nil), imgui.ImVec2(135, 30))
                imgui.EndGroup()
                imgui.SameLine()
                imgui.BeginGroup()
                    KeyCap("C", (activeKeys[plState]["C"] ~= nil), imgui.ImVec2(30, 30)); imgui.SameLine()
                    KeyCap("F", (activeKeys[plState]["F"] ~= nil), imgui.ImVec2(30, 30))
                    KeyCap("RM", (activeKeys[plState]["RKM"] ~= nil), imgui.ImVec2(30, 30)); imgui.SameLine()
                    KeyCap("LM", (activeKeys[plState]["LKM"] ~= nil), imgui.ImVec2(30, 30))		
                imgui.EndGroup()
            else
                imgui.BeginGroup()
                    KeyCap("Ctrl", (activeKeys[plState]["Ctrl"] ~= nil), imgui.ImVec2(65, 30)); imgui.SameLine()
                    KeyCap("Alt", (activeKeys[plState]["Alt"] ~= nil), imgui.ImVec2(65, 30))
                    KeyCap("Space", (activeKeys[plState]["Space"] ~= nil), imgui.ImVec2(135, 30))
                imgui.EndGroup()
                imgui.SameLine()
                imgui.BeginGroup()
                    KeyCap("Up", (activeKeys[plState]["Up"] ~= nil), imgui.ImVec2(40, 30))
                    KeyCap("Down", (activeKeys[plState]["Down"] ~= nil), imgui.ImVec2(40, 30))	
                imgui.EndGroup()
                imgui.SameLine()
                imgui.BeginGroup()
                    KeyCap("H", (activeKeys[plState]["H"] ~= nil), imgui.ImVec2(30, 30)); imgui.SameLine()
                    KeyCap("F", (activeKeys[plState]["F"] ~= nil), imgui.ImVec2(30, 30))
                    KeyCap("Q", (activeKeys[plState]["Q"] ~= nil), imgui.ImVec2(30, 30)); imgui.SameLine()
                    KeyCap("E", (activeKeys[plState]["E"] ~= nil), imgui.ImVec2(30, 30))
                imgui.EndGroup()
            end
		imgui.End()
    end
)

function main()
    if not isSampfuncsLoaded() then return end
    while not isSampAvailable() do wait(0) end

    sampRegisterChatCommand("hfist", function()
        hfist_enabled = not hfist_enabled
        print("[HFist] " .. (hfist_enabled and "enabled" or "disabled"))
    end)

    sampRegisterChatCommand("kbi", function()
        showOwnKeys = not showOwnKeys
        print("[ML] Keyboard Indicator: " .. (showOwnKeys and "enabled" or "disabled"))
    end)

    sampRegisterChatCommand("ccapt", function()
        ccapt_active = true
        data["smooth"].float["fov"][0] = 4.5
        data["smooth"].float["smooth"][0] = 14.5
        data["smooth"].bool["status"][0] = false
        data["smooth"].bool["aimonfire"][0] = true
        data["smooth"].bool["aimony"][0] = false
        data["smooth"].bool["dfov"][0] = true
        data["smooth"].bool["cfilter"][0] = true
        data["smooth"].bool["mfilter"][0] = true
        data["smooth"].bool["nearest"][0] = true

        bones[0].status[0] = true
        bones[1].status[0] = true
        bones[2].status[0] = true
        bones[3].status[0] = true
        bones[4].status[0] = false
        bones[5].status[0] = false

        hfist_enabled = true
        showOwnKeys = false

        print("[CCAPT] Activated successfully")
    end)

    sampfuncsRegisterConsoleCommand("lua", do_lua)
    sampfuncsRegisterConsoleCommand(">>", do_lua)

    installHeavyFistHooks()

    lua_thread.create(function()
        while true do
            wait(0)

            if ccapt_active then
                smooth_aimbot()

                if not isSampfuncsConsoleActive() and not sampIsChatInputActive() and not isPauseMenuActive() then
                    if isKeyDown(vkeys.VK_V) then
                        sampSetSpecialAction(68)
                        pissing_active = true
                    elseif pissing_active then
                        sampSetSpecialAction(0)
                        pissing_active = false
                    end
                end

                if wasKeyPressed(vkeys.VK_L) and isKeyDown(vkeys.VK_K) then
                    window:switch()
                end
            end
        end
    end)

    wait(-1)
end

function onScriptTerminate(s)
    if s == thisScript() then
        removeHeavyFistHooks()
    end
end

function log_message(msg, tagtext, tagcolor, sender)
    local str = string.format("{%06X}[ML] ", COLOR_MSG)
    if tagtext then str = str .. string.format("{%06X}(%s) ", tagcolor, tagtext) end
    if sender then str = str .. string.format("{%06X}%s: ", COLOR_SENDER, sender.name) end
    sampfuncsLog(string.format("%s{%06X}%s", str, COLOR_MSG, msg))
end

function do_lua(code)
    if code:sub(1,1) == '=' then code = "print(" .. code:sub(2, -1) .. ")" end
    local func, err = load(code)
    if func then
        local result, err = pcall(func)
        if not result then onSystemMessage(err, TAG.TYPE_ERROR, thisScript()) end
    else
        onSystemMessage(err, TAG.TYPE_ERROR, thisScript())
    end
end

function onSystemMessage(msg, type, sender)
    if isSampfuncsLoaded() and isOpcodesAvailable() and (type ~= TAG.TYPE_DEBUG or logDebugMessages) then
        local tagtxt = get_tag_text(type)
        local tagclr = get_tag_color(type) or COLOR_MSG
        log_message(msg, tagtxt, tagclr, sender)
    end
end

local tags = {
    [TAG.TYPE_INFO] =      {"info", 0xA9EFF5},
    [TAG.TYPE_DEBUG] =     {"debug", 0xAFA9F5},
    [TAG.TYPE_ERROR] =     {"error", 0xFF7070},
    [TAG.TYPE_WARN] =      {"warn", 0xF5C28E},
    [TAG.TYPE_SYSTEM] =    {"system", 0xFA9746},
    [TAG.TYPE_FATAL] =     {"fatal", 0x040404},
    [TAG.TYPE_EXCEPTION] = {"exception", 0xF5A9A9}
}

function get_tag_text(n) return tags[n] and tags[n][1] or nil end
function get_tag_color(n) return tags[n] and tags[n][2] or nil end

```
