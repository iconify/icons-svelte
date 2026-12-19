<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/p1t6l0-6o.css';
import '../../css/o/o4yl20bjp.css';
import '../../css/j/j-5z02b-v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p1t6l0-6o"/><path class="o4yl20bjp"/><path class="j-5z02b-v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:nem-xem-bold" {...props}></Icon>
