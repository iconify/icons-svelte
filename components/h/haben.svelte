<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_9pox2ct.css';
import '../../css/f/fegh_1i6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="o_9pox2ct"/><path class="fegh_1i6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:haben" {...props}></Icon>
