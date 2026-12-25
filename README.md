local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")

-- Configurações
local VIDA_EXTRA = 1e17 -- 100 quadrilhões (100.000.000.000.000.000)
local TECLA_ATIVACAO = Enum.KeyCode.H -- Tecla "H" para aumentar a vida

-- Função para aumentar a vida
local function aumentarVida()
	humanoid.MaxHealth = humanoid.MaxHealth + VIDA_EXTRA
	humanoid.Health = humanoid.MaxHealth -- Cura o personagem para o novo máximo
	print("Nova vida máxima:", humanoid.MaxHealth)
end

-- Detecta quando a tecla é pressionada
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end -- Ignora se o jogador estiver digitando no chat
	
	if input.KeyCode == TECLA_ATIVACAO then
		aumentarVida()
	end
end)
