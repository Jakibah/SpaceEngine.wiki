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
This class is used in the TexturedModel class that contains a ModelTexture and a RawModel.