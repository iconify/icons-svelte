<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nporhcc9l.css';
import '../../css/f/fj-6xh4wb.css';
import '../../css/s/su3lrnb2n.css';
import '../../css/i/izfxc0-ao.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nporhcc9l"/><g class="fj-6xh4wb"><path class="su3lrnb2n"/><path class="izfxc0-ao"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-cross-twotone" {...props}></Icon>
