<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yl78c4b_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yl78c4b_u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:waveform" {...props}></Icon>
