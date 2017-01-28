The models package contains everything you need to implement 3D models into your games.


# RawModel

       `public class RawModel {
	
	private int vaoID;
	private int vertexCount;
	
	public RawModel(int vaoID, int vertexCount){
		this.vaoID = vaoID;
		this.vertexCount = vertexCount;
	}

	public int getVaoID() {
		return vaoID;
	}

	public int getVertexCount() {
		return vertexCount;
	}

        }`

The RawModel class is a container for the ID of a VAO and the vertex count of a model.
This class is used in the [TexturedModel](https://github.com/Jakibah/SpaceEngine/wiki/Models#texturedmodel) class that contains a ModelTexture and a [RawModel](https://github.com/Jakibah/SpaceEngine/wiki/Models#rawmodel).

# TexturedModel

`

        public class TexturedModel {
	
	private RawModel rawModel;
	private ModelTexture texture;
	
	public TexturedModel(RawModel model, ModelTexture texture){
		this.rawModel = model;
		this.texture = texture;
	}

	public RawModel getRawModel() {
		return rawModel;
	}

	public ModelTexture getTexture() {
		return texture;
	}
	

        }
`
The TexturedModel class is a container that contains a [RawModel](https://github.com/Jakibah/SpaceEngine/wiki/Models#rawmodel) and a ModelTexture. TexturedModels can be drawn by the 
render method in the Render class. 