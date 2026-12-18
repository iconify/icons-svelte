<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/h/hquwynbbz.css';
import '../../css/w/w1fmrkb0u.css';
import '../../css/b/b-n8jybyg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="hquwynbbz"/><path class="w1fmrkb0u"/><path class="b-n8jybyg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:user-hexagon" {...props}></Icon>
