<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kw9w63zrf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="kw9w63zrf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:replace-thin" {...props}></Icon>
