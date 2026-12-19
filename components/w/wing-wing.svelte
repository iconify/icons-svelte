<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/b/b6yfdwusi.css';
import '../../css/z/zv8byg0nn.css';
import '../../css/h/he2dzd4fd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="b6yfdwusi"/><path class="zv8byg0nn"/><path class="he2dzd4fd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wing-wing" {...props}></Icon>
