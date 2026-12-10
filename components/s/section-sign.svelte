<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d_kctccyc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="d_kctccyc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:section-sign" {...props}></Icon>
