<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/om54udw2v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="om54udw2v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:klique" {...props}></Icon>
