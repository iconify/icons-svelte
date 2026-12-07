<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t3mflobvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t3mflobvg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-arrow-down-left-exit" {...props}></Icon>
