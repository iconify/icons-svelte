<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ffxgf79jv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ffxgf79jv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:timer-slash-thin" {...props}></Icon>
