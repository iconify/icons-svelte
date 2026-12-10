<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sti8czi6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="sti8czi6j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:dockhand-light" {...props}></Icon>
