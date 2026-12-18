<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m-gv-dx8u.css';
import '../../css/x/x5_1qgbgk.css';
import '../../css/b/b9pgbwb8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m-gv-dx8u"/><path class="x5_1qgbgk"/><rect class="b9pgbwb8f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:seek-back" {...props}></Icon>
