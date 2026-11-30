<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iy6hq9bqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iy6hq9bqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ros-logo-filled" {...props}></Icon>
