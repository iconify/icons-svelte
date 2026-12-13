<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qx7fx5ymf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="qx7fx5ymf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-curation-dark" {...props}></Icon>
