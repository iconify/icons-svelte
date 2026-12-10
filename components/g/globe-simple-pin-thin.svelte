<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v2c_5pbgi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="v2c_5pbgi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-simple-pin-thin" {...props}></Icon>
