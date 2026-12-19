<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h3ib785wo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h3ib785wo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:send-2-bold" {...props}></Icon>
