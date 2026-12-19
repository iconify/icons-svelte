<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/y/ydhbmbcgi.css';
import '../../css/y/y20wihifn.css';
import '../../css/f/fa1sz65eg.css';
import '../../css/d/d1lrkmlqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="ydhbmbcgi"/><path class="y20wihifn"/></g><path class="fa1sz65eg"/><path class="d1lrkmlqi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:send-duotone" {...props}></Icon>
