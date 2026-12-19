<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dii5ujixt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dii5ujixt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-simple-week" {...props}></Icon>
