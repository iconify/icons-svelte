<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vnq-xj-pn.css';
import '../../css/d/d7ktt6bfn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="vnq-xj-pn"/><path class="d7ktt6bfn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jobrat" {...props}></Icon>
