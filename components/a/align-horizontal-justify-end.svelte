<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jkhfx1b8m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jkhfx1b8m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-horizontal-justify-end" {...props}></Icon>
