<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sarzqkbwx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sarzqkbwx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:camera-bold" {...props}></Icon>
