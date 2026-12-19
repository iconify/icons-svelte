<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g3l3-sakd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g3l3-sakd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:alarm-clock" {...props}></Icon>
