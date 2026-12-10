<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n_77edd_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="n_77edd_v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-europe-bold" {...props}></Icon>
