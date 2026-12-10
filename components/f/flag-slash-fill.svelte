<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f8xk5fbav.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="f8xk5fbav"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:flag-slash-fill" {...props}></Icon>
