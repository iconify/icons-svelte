<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/i/iw-35jbot.css';
import '../../css/p/pi381j8ji.css';
import '../../css/j/jmurw0bvs.css';
import '../../css/v/v2nmbtdke.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="iw-35jbot"/><path class="pi381j8ji"/></g><path class="jmurw0bvs"/><path class="v2nmbtdke"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:facebook-duotone" {...props}></Icon>
