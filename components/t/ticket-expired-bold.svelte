<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v4zqps91p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v4zqps91p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-expired-bold" {...props}></Icon>
