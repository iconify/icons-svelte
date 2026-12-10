<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n5k0g7bwj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="n5k0g7bwj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-simple-clock-fill" {...props}></Icon>
