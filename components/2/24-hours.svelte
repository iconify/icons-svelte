<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pfmtbstwa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pfmtbstwa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:24-hours" {...props}></Icon>
