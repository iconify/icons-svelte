<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dhdep1sap.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="dhdep1sap"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:trumpet-fill" {...props}></Icon>
