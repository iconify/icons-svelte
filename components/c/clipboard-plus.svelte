<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h4ag8mrme.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="h4ag8mrme"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clipboard-plus" {...props}></Icon>
