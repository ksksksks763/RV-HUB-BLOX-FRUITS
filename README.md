-- SERVIÇOS
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local hrp = character:WaitForChild("HumanoidRootPart")

-- CONFIGURAÇÕES
local ChestNames = { "Chest", "GoldenChest", "DiamondChest" }
local FruitNames = { "Fruit", "Blox Fruit", "DevilFruit" }

local StoreFruitInBackpack = true
local AutoChestEnabled = true
local AutoFruitEnabled = true

-- UTILS
local function isValid(obj, list)
    for _, name in pairs(list) do
        if obj.Name == name then
            return true
        end
    end
    return false
end

local function touch(part)
    firetouchinterest(hrp, part, 0)
    task.wait(0.1)
    firetouchinterest(hrp, part, 1)
end

-- ENCONTRAR MAIS PRÓXIMO
local function findClosest(list)
    local closest, shortest = nil, math.huge
    for _, obj in ipairs(workspace:GetChildren()) do
        if obj:IsA("Model") or obj:IsA("Part") then
            if isValid(obj, list) then
                local root = obj:FindFirstChild("HumanoidRootPart") or obj:FindFirstChild("Handle") or obj
                if root and root:IsA("BasePart") and obj:IsDescendantOf(workspace) then
                    local dist = (hrp.Position - root.Position).Magnitude
                    if dist < shortest then
                        closest = root
                        shortest = dist
                    end
                end
            end
        end
    end
    return closest
end

-- AUTO COLETA DE BAÚS
task.spawn(function()
    while AutoChestEnabled do
        local chest = findClosest(ChestNames)
        if chest then
            hrp.CFrame = chest.CFrame + Vector3.new(0, 2, 0)
            touch(chest)
        else
            task.wait(1)
        end
        task.wait(0.5)
    end
end)

-- AUTO COLETA DE FRUTAS
task.spawn(function()
    while AutoFruitEnabled do
        local fruit = findClosest(FruitNames)
        if fruit then
            hrp.CFrame = fruit.CFrame + Vector3.new(0, 2, 0)
            touch(fruit)

            -- OPCIONAL: mover para mochila
            if StoreFruitInBackpack and fruit.Parent == character then
                fruit.Parent = player.Backpack
            end
        else
            task.wait(1)
        end
        task.wait(0.5)
    end
end)
