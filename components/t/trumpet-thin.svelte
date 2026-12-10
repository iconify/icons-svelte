<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tc8qes9ka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="tc8qes9ka"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:trumpet-thin" {...props}></Icon>
