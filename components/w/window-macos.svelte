<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z6_271kjv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z6_271kjv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-macos" {...props}></Icon>
