<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b7e_g1bde.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="b7e_g1bde"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:trumpet-light" {...props}></Icon>
