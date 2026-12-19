<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/soo5d494k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="soo5d494k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-left-line" {...props}></Icon>
