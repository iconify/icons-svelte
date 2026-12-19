<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/smwc-1b3e.css';
import '../../css/h/h8js1jbqv.css';
import '../../css/z/zmvae2jib.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="smwc-1b3e"/><path class="h8js1jbqv"/><path class="zmvae2jib"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-open-outline" {...props}></Icon>
