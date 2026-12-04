<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t73sy26fo.css';
import '../../css/h/h4wndibgg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="t73sy26fo"/><circle class="h4wndibgg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:sitewatcher" {...props}></Icon>
