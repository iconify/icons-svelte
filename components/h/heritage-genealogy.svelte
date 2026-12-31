<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f36tfjbpm.css';
import '../../css/x/xujrmmk8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="f36tfjbpm"/><path class="xujrmmk8q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:heritage-genealogy" {...props}></Icon>
