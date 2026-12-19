<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ckhy-ffey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ckhy-ffey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:link" {...props}></Icon>
