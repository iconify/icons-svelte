<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gccmqrb_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gccmqrb_n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-star-8-round-2" {...props}></Icon>
