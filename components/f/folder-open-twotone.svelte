<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/in1dviszv.css';
import '../../css/m/m74ra7j7q.css';
import '../../css/y/y4h1n14qi.css';
import '../../css/g/g8d1idd1x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="m74ra7j7q"/><path class="y4h1n14qi"/><path class="g8d1idd1x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-open-twotone" {...props}></Icon>
