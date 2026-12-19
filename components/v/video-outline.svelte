<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g-byyr1jn.css';
import '../../css/l/lee4hjbjm.css';
import '../../css/g/g7rhncfjp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g-byyr1jn"/><path class="lee4hjbjm"/><path class="g7rhncfjp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-outline" {...props}></Icon>
