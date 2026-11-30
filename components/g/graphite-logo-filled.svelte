<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ni_tt2lfq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ni_tt2lfq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:graphite-logo-filled" {...props}></Icon>
