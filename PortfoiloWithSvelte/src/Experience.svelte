<script>
import { T } from '@threlte/core';

</script>


<T.Mesh position={[0, -2, 0]} scale={10} rotation.x={-Math.PI / 2}>
    <T.PlaneGeometry />
    <T.MeshBasicMaterial  />
</T.Mesh>



<T.Mesh position={[-3, -1, 0]} scale={1.5}>
    <T.BoxGeometry />
    <T.MeshBasicMaterial color='orange' />
</T.Mesh>

  <T.Mesh position={[0, -1, 0]} rotation.x={-Math.PI / 2}>
    <T.TorusGeometry />
    <T.MeshNormalMaterial />
</T.Mesh>


  <T.Mesh position={[3, 0, 0]}>
    <T.CylinderGeometry args={[.5,.5, 3 ,16]}/>
    <T.MeshBasicMaterial color={'red'} />
</T.Mesh>