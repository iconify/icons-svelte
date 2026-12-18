<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k8vyzim1f.css';
import '../../css/k/kwvav1b0n.css';
import '../../css/g/gqi_96bmp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k8vyzim1f"/><rect class="kwvav1b0n"/><circle class="gqi_96bmp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chess-knight" {...props}></Icon>
