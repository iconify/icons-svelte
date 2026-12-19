<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rf0a8h5rv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rf0a8h5rv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:quote-down-circle-bold" {...props}></Icon>
