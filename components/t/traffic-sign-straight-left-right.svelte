<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ac8gjjejl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ac8gjjejl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-straight-left-right" {...props}></Icon>
