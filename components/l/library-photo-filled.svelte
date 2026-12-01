<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/jxg6z63sx.css';
import '../../css/u/u5f4ubbnj.css';
import '../../css/o/ozlvp0pyr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jxg6z63sx"/><path class="u5f4ubbnj"/><path class="ozlvp0pyr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:library-photo-filled" {...props}></Icon>
