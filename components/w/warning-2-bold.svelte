<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u79murnwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u79murnwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:warning-2-bold" {...props}></Icon>
