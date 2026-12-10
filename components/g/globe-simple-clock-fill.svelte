<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/afh4y8qpn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="afh4y8qpn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-simple-clock-fill" {...props}></Icon>
