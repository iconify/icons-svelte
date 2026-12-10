<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o0syhpdmk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="o0syhpdmk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-warning" {...props}></Icon>
