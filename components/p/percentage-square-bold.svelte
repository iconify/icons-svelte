<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bg31cd8zx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bg31cd8zx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:percentage-square-bold" {...props}></Icon>
