<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j2neapb0q.css';
import '../../css/p/p4qd48r1i.css';
import '../../css/x/x40cfrb2b.css';
import '../../css/b/blil4ds5p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j2neapb0q"/><path class="p4qd48r1i"/><path class="x40cfrb2b"/><path class="blil4ds5p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zodiac-ophiuchus-duotone" {...props}></Icon>
