<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/i/iy1p1vhxy.css';
import '../../css/n/np7gywwgf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<g class="nrj6p8qat"><path class="iy1p1vhxy"/><path class="np7gywwgf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-duotone:loader" {...props}></Icon>
