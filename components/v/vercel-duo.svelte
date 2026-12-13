<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c201mrift.css';
import '../../css/m/m47midzaa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c201mrift secondary"/><path class="m47midzaa primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:vercel-duo" {...props}></Icon>
