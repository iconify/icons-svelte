<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hr1adwb8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hr1adwb8x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:send-up" {...props}></Icon>
