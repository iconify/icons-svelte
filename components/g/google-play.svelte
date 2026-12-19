<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/i/i9701bbnf.css';
import '../../css/u/urzi3xbvi.css';
import '../../css/a/a1dpacbuc.css';
import '../../css/s/s6zs1gg5f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="i9701bbnf"/><path class="urzi3xbvi"/><path class="a1dpacbuc"/><path class="s6zs1gg5f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:google-play" {...props}></Icon>
