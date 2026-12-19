<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yxys5hyso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yxys5hyso"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-search-bold" {...props}></Icon>
