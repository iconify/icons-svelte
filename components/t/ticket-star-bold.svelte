<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hvnpc6_0y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hvnpc6_0y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-star-bold" {...props}></Icon>
