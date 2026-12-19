<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iyt_v3bxj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iyt_v3bxj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-right-left" {...props}></Icon>
