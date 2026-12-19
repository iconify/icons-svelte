<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ajukr-bfb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ajukr-bfb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-management-2" {...props}></Icon>
