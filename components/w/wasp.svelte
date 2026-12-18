<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/ou244bblc.css';
import '../../css/m/malqmdu6o.css';
import '../../css/r/r27u22byj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ou244bblc"/><circle class="malqmdu6o"/><path class="r27u22byj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wasp" {...props}></Icon>
