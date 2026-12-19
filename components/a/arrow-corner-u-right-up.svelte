<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hap52fbqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hap52fbqi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-corner-u-right-up" {...props}></Icon>
