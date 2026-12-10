<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cku-ppugd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="cku-ppugd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:shield-question" {...props}></Icon>
