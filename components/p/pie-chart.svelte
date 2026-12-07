<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aw21km8yh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aw21km8yh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="codex:pie-chart" {...props}></Icon>
