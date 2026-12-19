<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fw53nyb3p.css';
import '../../css/h/he885zw8m.css';
import '../../css/s/sdxnsprbk.css';
import '../../css/j/j25mbwbhq.css';
import '../../css/d/dfhmwyylg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fw53nyb3p"/><path class="he885zw8m"/><path class="sdxnsprbk"/><path class="j25mbwbhq"/><path class="dfhmwyylg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-hashtag-bold" {...props}></Icon>
