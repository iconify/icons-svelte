<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i5l8naceo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i5l8naceo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:user-record-solid" {...props}></Icon>
