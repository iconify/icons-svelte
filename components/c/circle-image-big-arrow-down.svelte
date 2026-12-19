<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/frsvpq-5u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="frsvpq-5u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-big-arrow-down" {...props}></Icon>
