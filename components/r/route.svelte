<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/u/uee4f6byn.css';
import '../../css/m/m93ufpblb.css';
import '../../css/n/n9mhfacyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="uee4f6byn"/><path class="m93ufpblb"/><path class="n9mhfacyt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:route" {...props}></Icon>
