<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bie38c9ud.css';
import '../../css/v/vd8knob0s.css';
import '../../css/d/dsm1y1bxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bie38c9ud"/><path class="vd8knob0s"/><path class="dsm1y1bxp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:pen-add-bold" {...props}></Icon>
