<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/g/gr7itac0z.css';
import '../../css/z/z2u-8kbmj.css';
import '../../css/x/x8c5sfblk.css';
import '../../css/s/s-eo7wblq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="gr7itac0z"/><path class="z2u-8kbmj"/></g><path class="x8c5sfblk"/><path class="s-eo7wblq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dislike-duotone" {...props}></Icon>
