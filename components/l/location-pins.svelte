<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wb7j6jjsl.css';
import '../../css/r/rey8gqfmm.css';
import '../../css/m/m8t543s1j.css';
import '../../css/b/bo3dkf5md.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wb7j6jjsl"/><circle class="rey8gqfmm"/><path class="m8t543s1j"/><circle class="bo3dkf5md"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:location-pins" {...props}></Icon>
