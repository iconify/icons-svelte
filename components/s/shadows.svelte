<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ymenwd7km.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ymenwd7km"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shadows" {...props}></Icon>
