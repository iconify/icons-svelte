<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hun7fm_1n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="hun7fm_1n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:woozy-face-in-circle-outline" {...props}></Icon>
