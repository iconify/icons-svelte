<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/in1dviszv.css';
import '../../css/f/fk9ji2bdv.css';
import '../../css/c/crk5c2bhc.css';
import '../../css/a/a81jjxb-r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="fk9ji2bdv"/><path class="crk5c2bhc"/><path class="a81jjxb-r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:nem-xem" {...props}></Icon>
