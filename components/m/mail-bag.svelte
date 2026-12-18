<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jcr791brp.css';
import '../../css/r/r0_y0z1pe.css';
import '../../css/s/s_h0rzkea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jcr791brp"/><rect class="r0_y0z1pe"/><path class="s_h0rzkea"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:mail-bag" {...props}></Icon>
