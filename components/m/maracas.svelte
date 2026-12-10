<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jick3p7ef.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="jick3p7ef"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:maracas" {...props}></Icon>
