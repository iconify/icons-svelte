<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/l/lgrsz6ayt.css';
import '../../css/c/ccf255bgl.css';
import '../../css/r/rnpd2kbvx.css';
import '../../css/i/i12xy3bhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="lgrsz6ayt"/><path class="ccf255bgl"/></g><path class="rnpd2kbvx"/><path class="i12xy3bhs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-2-duotone" {...props}></Icon>
