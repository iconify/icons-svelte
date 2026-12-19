<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/w/w645kf2ef.css';
import '../../css/h/h80cdyihp.css';
import '../../css/r/r8hbznlll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="w645kf2ef"/><path class="h80cdyihp"/></g><path class="r8hbznlll"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:thorchain-rune-duotone" {...props}></Icon>
