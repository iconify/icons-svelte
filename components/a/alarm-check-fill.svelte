<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cjagcdc1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="cjagcdc1q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-check-fill" {...props}></Icon>
