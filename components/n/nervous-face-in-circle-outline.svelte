<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qto8wwrwa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="qto8wwrwa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:nervous-face-in-circle-outline" {...props}></Icon>
