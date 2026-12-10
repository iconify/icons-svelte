<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o18lb3_yo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="o18lb3_yo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:gift-card-thin" {...props}></Icon>
