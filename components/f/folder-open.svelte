<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/in1dviszv.css';
import '../../css/m/m74ra7j7q.css';
import '../../css/z/zskaw903y.css';
import '../../css/y/y32t28bbb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="m74ra7j7q"/><path class="zskaw903y"/><path class="y32t28bbb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-open" {...props}></Icon>
