<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rx9sr_4cj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rx9sr_4cj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:outlet-type-h-solid" {...props}></Icon>
