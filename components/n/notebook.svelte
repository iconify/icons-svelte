<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xb2jb3mmo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xb2jb3mmo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:notebook" {...props}></Icon>
