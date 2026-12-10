<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v5mkl8bao.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="v5mkl8bao"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:accordion-bold" {...props}></Icon>
