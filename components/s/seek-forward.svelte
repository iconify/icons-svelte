<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o76dtdb2y.css';
import '../../css/x/xkve_acdr.css';
import '../../css/b/b9pgbwb8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o76dtdb2y"/><path class="xkve_acdr"/><rect class="b9pgbwb8f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:seek-forward" {...props}></Icon>
