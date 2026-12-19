<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/i/ixkpw5wnj.css';
import '../../css/r/rgod9ubiu.css';
import '../../css/f/fcmbosbiw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="ixkpw5wnj"/><path class="rgod9ubiu"/></g><path class="fcmbosbiw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:security-duotone" {...props}></Icon>
