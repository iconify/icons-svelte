<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vwua8m75s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vwua8m75s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-double-left-line" {...props}></Icon>
