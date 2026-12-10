<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/psn0m4zwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="psn0m4zwq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-clock-fill" {...props}></Icon>
