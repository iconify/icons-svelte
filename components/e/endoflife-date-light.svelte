<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jry2i2kbb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="jry2i2kbb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:endoflife-date-light" {...props}></Icon>
