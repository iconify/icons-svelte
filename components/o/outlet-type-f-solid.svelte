<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uo4vui4ds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uo4vui4ds"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:outlet-type-f-solid" {...props}></Icon>
