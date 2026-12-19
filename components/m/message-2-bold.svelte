<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pp2d2isxi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pp2d2isxi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-2-bold" {...props}></Icon>
