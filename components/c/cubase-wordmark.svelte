<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dae7x2ufe.css';
import '../../css/v/vi_4l5bfi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="dae7x2ufe"/><path class="vi_4l5bfi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:cubase-wordmark" {...props}></Icon>
