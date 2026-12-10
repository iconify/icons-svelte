<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ndz029bgg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ndz029bgg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:money-bag-fill" {...props}></Icon>
