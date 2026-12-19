<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vswmw58ni.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vswmw58ni"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-up-bold" {...props}></Icon>
