<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r9puswbwm.css';
import '../../css/b/beene2b4z.css';
import '../../css/j/jhh2bzxrz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r9puswbwm"/><path class="beene2b4z"/><path class="jhh2bzxrz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:gallery-edit-bold" {...props}></Icon>
