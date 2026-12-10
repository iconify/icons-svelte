<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vvppzluli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="vvppzluli"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-simple-clock-light" {...props}></Icon>
