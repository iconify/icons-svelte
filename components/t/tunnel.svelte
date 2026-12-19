<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m5n5xfb7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m5n5xfb7k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tunnel" {...props}></Icon>
