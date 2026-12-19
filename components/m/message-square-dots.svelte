<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x6_w7acyb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x6_w7acyb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-dots" {...props}></Icon>
