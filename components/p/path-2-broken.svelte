<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iy0cyac9x.css';
import '../../css/x/xlm__27-b.css';
import '../../css/p/pb09u_b5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iy0cyac9x"/><path class="xlm__27-b"/><path class="pb09u_b5h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:path-2-broken" {...props}></Icon>
