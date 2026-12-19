<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g9a_q9ski.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g9a_q9ski"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-audio-wave-2" {...props}></Icon>
