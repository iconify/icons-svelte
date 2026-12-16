<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yq3ntjo_p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="yq3ntjo_p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:tired-face-in-circle-outline" {...props}></Icon>
