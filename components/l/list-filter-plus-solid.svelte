<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vrmxs7bzz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vrmxs7bzz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:list-filter-plus-solid" {...props}></Icon>
