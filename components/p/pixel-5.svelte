<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hpb_i-w8y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="hpb_i-w8y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pixel-5" {...props}></Icon>
