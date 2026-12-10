<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hvnw8qb1x.css';
import '../../css/p/p9h_apccy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="hvnw8qb1x"/><path class="p9h_apccy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:farna-control" {...props}></Icon>
