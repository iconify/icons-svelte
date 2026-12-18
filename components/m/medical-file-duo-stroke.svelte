<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xr9s8gbag.css';
import '../../css/y/yiww8n5na.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xr9s8gbag"/><path class="yiww8n5na"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-file-duo-stroke" {...props}></Icon>
