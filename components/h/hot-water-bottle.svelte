<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u1a30ijvt.css';
import '../../css/h/h18ufpzwr.css';
import '../../css/r/r-ctvfbvp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u1a30ijvt"/><rect class="h18ufpzwr"/><path class="r-ctvfbvp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hot-water-bottle" {...props}></Icon>
