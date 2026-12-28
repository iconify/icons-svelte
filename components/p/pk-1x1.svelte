<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j85aj7b1i.css';
import '../../css/e/e2_g58t-h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="j85aj7b1i"/><path class="e2_g58t-h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:pk-1x1" {...props}></Icon>
