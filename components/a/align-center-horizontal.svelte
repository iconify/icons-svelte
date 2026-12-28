<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t8340cc2w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t8340cc2w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-center-horizontal" {...props}></Icon>
