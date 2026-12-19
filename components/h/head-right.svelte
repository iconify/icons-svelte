<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xegt6jbrm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xegt6jbrm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:head-right" {...props}></Icon>
