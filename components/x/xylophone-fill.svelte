<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x8u5zi16y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="x8u5zi16y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:xylophone-fill" {...props}></Icon>
