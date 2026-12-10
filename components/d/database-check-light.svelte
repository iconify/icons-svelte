<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l-ly4bcvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="l-ly4bcvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-check-light" {...props}></Icon>
