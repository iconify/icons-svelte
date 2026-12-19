<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/z20ml-37l.css';
import '../../css/b/beene2b4z.css';
import '../../css/j/jhh2bzxrz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="z20ml-37l"/><path class="beene2b4z"/><path class="jhh2bzxrz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:gallery-remove-bold" {...props}></Icon>
