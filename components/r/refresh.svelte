<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c9_0_lq5t.css';
import '../../css/h/h5p28b3bs.css';
import '../../css/r/rkmvp3bny.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c9_0_lq5t"/><path class="h5p28b3bs"/><path class="rkmvp3bny"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:refresh" {...props}></Icon>
