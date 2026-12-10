<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cp7qub0oa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="cp7qub0oa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:heart-slash-light" {...props}></Icon>
