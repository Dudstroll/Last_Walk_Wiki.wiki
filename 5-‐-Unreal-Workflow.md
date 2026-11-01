# Blender Import

Ao importar o arquivo FBX siga as instruções apresentadas abaixo para importação:
1. Adicione as pastas respectivas para a static mesh que será importada, lembre-se de seguir a estrutura de diretórios apresentada no Wiki;
2. Importe a mesh e siga as configurações de importação apresentadas abaixo na sessão **Import FBX**;
3. Importe as texturas da static mesh e configure-as corretamente.
4. Crie instancias de materiais baseados nos materiais padrões do projeto de acordo ao seu tipo de shading, nomeie-os seguindo as Regras de Nomenclatura apresentadas no Wiki e configure-os no editor de arquivos FBX.
5. Configure o LOD utilizando o sistema de criação de LOD automático da Unreal Engine, Lembre-se de seguir as orientações apresentadas na sessão **LOD Configuration** abaixo.

# Import FBX:
### Aba: General

* **Pipeline Stack Preset:** `Assets`.
* **Import Offset Translation / Rotation:** `0, 0, 0`.
* **Import Offset Uniform Scale:** `1.0`.

> Use offsets apenas para corrigir um problema pontual. O ideal é resolver na exportação do Blender.

### Aba: Static Meshes

* **Common Meshes:**
    * **Force All Mesh as Type:** `None`.
    * **Auto Detect Mesh Type:** `Enable`.
    * **Import LODs:** `Disable` (ative somente se o FBX tiver LODs).
    * **Bake Meshes:** `Enable`. Se o pivot do objeto precisar ser respeitado, use `Disable` e ative `Bake Pivot Meshes`.
    * **Keep Sections Separate:** `Disable`.
    * **Vertex Color Import Option:** `Replace`.
    * **Import Sockets:** `Enable`.
* **Build:**
    * **Recompute Normals:** `Disable`
    * **Recompute Tangents:** `Disable`.
    * **Use Mikk TSpace:** `Enable` (mesmo padrão do Blender, mantém o normal map consistente).
    * **Compute Weighted Normals:** `Enable`.
    * **Use High Precision Tangent Basis:** `Disable`.
    * **Use Full Precision UVs:** `Disable`.
    * **Remove Degenerates:** `Disable`.
* **Static Meshes:**
    * **Import Static Meshes:** `Enable`.
    * **Combine Static Meshes:** `Disable`.
    * **LOD Group:** selecione conforme o tipo de objeto (ex.: `None` para props simples).
    * **Auto Compute LOD Screen Sizes:** `Enable`.
* **Collision:**
    * **Import Collisions:** `Enable`.
    * **Import Collisions According To Mesh Name:** `Enable` (use o prefixo `UCX_` no Blender, ex.: `UCX_NomeDoMesh_01`).
    * **One Convex Hull Per UCX:** `Enable`.
    * **Fallback Collision Type:** `18DOP Simplified` (ajuste depois no Static Mesh Editor se necessário).
* **Build (Nanite e Lightmap):**
    * **Build Nanite:** `Disable` Ative apenas em malhas configuradas para isso.
    * **Generate Lightmap UVs:** `Disable

### Aba: Skeletal Meshes

* **Common Skeletal Meshes and Animations:**
    * **Skeleton:** `None` na primeira importação (cria um esqueleto novo). Nas importações seguintes, selecione o esqueleto existente para reaproveitá-lo.
    * **Import Only Animations:** `Disable` (ative somente ao importar animações para um esqueleto já existente).
* **Skeletal Meshes:**
    * **Import Skeletal Meshes:** `Enable`.
    * **Create Physics Asset:** `Enable` (refine depois no Physics Asset Editor).
    * **Import Morph Targets:** `Enable` somente se o modelo usa Shape Keys no Blender.
    * **Merge Morph Targets with Same Name:** `Disable`.
    * **Import Vertex Attributes:** `Disable` (a menos que use atributos customizados nos vértices).
    * **Update Skeleton Reference Pose:** `Disable` (evita alterar a pose de referência de um esqueleto compartilhado).
    * **Use T0 As Ref Pose:** `Disable`.
* **Build:**
    * **Recompute Normals / Recompute Tangents / Use Mikk TSpace:** mesmos valores da aba Static Meshes.
    * **Threshold Position / Tangent Normal / UV:** manter o padrão.

> Todos os skeletal meshes que compartilham o mesmo esqueleto devem apontar para o mesmo `Skeleton`, caso contrário as animações não ficam compatíveis entre eles.

### Aba: Animations

* **Animations:**
    * **Import Animations:** `Enable` somente se o FBX contém animações.
    * **Animation Length:** `Exported Time` (usa o intervalo definido na exportação do Blender).
    * **Import Bone Tracks:** `Enable`.
    * **Import Attribute Curves:** `Enable` (necessário para curvas de morph targets e custom properties).
    * **Use 30Hz to Bake Bone Animation:** `Disable` (mantém a taxa de amostragem original).
    * **Snap to Closest Frame Boundary:** `Enable`.
    * **Remove Curve Redundant Keys:** `Disable`.
    * **Delete Existing Morph Target Curves:** `Disable`.

> Defina o frame rate do Blender (ex.: 30 ou 60 fps) igual ao do projeto para evitar animações com velocidade diferente na Unreal.

### Aba: Materials

* **Materials:**
    * **Import Materials:** `Disable` O material utilizado no modelo deve ser um Material Instance baseado em algum material já existente no projeto (verifique com o Tech Artist).

> Os nomes dos materiais no Blender viram os nomes dos slots na Unreal. Use nomes claros e únicos seguindo as **Regras de Nomenclatura**.

### Aba: Textures

* **Textures:**
    * **Import Textures:** `Disable` Importe as texturas manualmente posteriormente.

# Import Textures
Ao importar os mapas das texturas siga as instruções apresemtadas abaixo para importação:

**OBS:** O ChannelPack Map deve ser configurado seguindo a seguinte ordem de mapas em seus respectivos canais RGB: `AORM` (Ambient Occlusion, Roughness, Metallic)
<br /><br />

1. Adicione as pastas respectivas para a textura que será importada, lembre-se de seguir a estrutura de diretórios apresentada no Wiki;
2. Importe as texturas e siga as configurações de arquivo apresentadas abaixo:
* **Configuração de texturas por tipo:**
  * **Albedo Map:** 
    * **Texture Group:** Selecione um grupo de acordo com o tipo de objeto: `World, Character, Weapon, Vehicle, Effects, UI`.
    * **Compression Settings:** `Default (DXT1/5, BC1/3 on DX11)`.
    * **sRGB:** `Enable`.
    * **Filter:** `Default (from Texture Group)`.

  * **Normal Map:**
    * **Texture Group:** Selecione um grupo de acordo com o tipo de objeto: `WorldNormalMap, CharacterNormalMap, WeaponNormalMap, VehicleNormalMap`.
    * **Compression Settings:** `Normalmap (DXT5, BC5 on DX11)`.
    * **sRGB:** `Disable`.
    * **Filter:** `Default (from Texture Group)`.

  * **ChannelPack Map:**
    * **Texture Group**: Selecione um grupo de acordo com o tipo de objeto: `World, Character, Weapon, Vehicle, Effects, UI`.
    * **Compression Settings:** `Default (DXT1/5, BC1/3 on DX11)`.
    * **sRGB:** `Disable`.
    * **Filter:** `Tri-linear`.

  * **Height Map:**
    * **Texture Group**: Selecione um grupo de acordo com o tipo de objeto: `World, Character, Weapon, Vehicle, Effects, UI`.
    * **Compression Settings:** `Grayscale (G8/16, RGB8 sRGB)`.
    * **sRGB:** `Disable`.
    * **Filter:** `Tri-linear`.

  * **Mask Map:**
    * **Texture Group**: Selecione um grupo de acordo com o tipo de objeto: `World, Character, Weapon, Vehicle, Effects, UI`.
    * **Compression Settings:** `Mask (no sRGB)` ou `Grayscale (G8/16, RGB8 sRGB)`.
    * **sRGB:** `Disable`.
    * **Filter:** `Default (from Texture Group)` or `Tri-linear`.
<br /><br />

# Material Configuration
Para adicionar materiais aos modelos 3D, siga as instruções apresentadas abaixo:
<br /><br />

1. Adicione as pastas respectivas para os materiais que serão adicionados, lembre-se de seguir a estrutura de diretórios apresentada no Wiki;
2. Crie Instâncias dos materiais bases do projeto que se encontram na pasta `Content/VFX/Shaders`.
3. Nomeie-os seguindo as Regras de Nomenclatura apresentadas no Wiki e configure-os no editor de arquivos FBX.
4. Mova as Instâncias criadas para as respectivas pastas adicionadas.
5. Configure o Material Instance.
6. Adicione o material ao modelo 3D através do editor de arquivos FBX.


# LOD Configuration



# Level Instance
Assista ao seguinte vídeo sobre o uso do Level Instance:
[![Video Thumbnail](https://github.com/user-attachments/assets/0ab05384-bfe5-4cf1-ac67-092229f2cec1)](https://youtu.be/MOIXPN_IUkw)

Procedimentos para uso nos projetos:
1. Crie o PREFAB do Level Instance
2. Defina o nome do prefab seguindo as Regras de Nomenclatura presentes no Wiki
3. Salve na pasta respectiva seguindo a Estrutura de Diretórios presente no Wiki
