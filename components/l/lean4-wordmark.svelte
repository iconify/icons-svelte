<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p3ab3ebri.css';
import '../../css/p/p93tbx-xu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="p3ab3ebri"/><path class="p93tbx-xu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:lean4-wordmark" {...props}></Icon>
