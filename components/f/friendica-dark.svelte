<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o4l3__i_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="o4l3__i_n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:friendica-dark" {...props}></Icon>
