<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vyc5xubel.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="vyc5xubel"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:flag-slash-light" {...props}></Icon>
