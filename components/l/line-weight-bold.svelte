<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dlafmy6ug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="dlafmy6ug"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:line-weight-bold" {...props}></Icon>
