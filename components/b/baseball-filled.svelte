<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ol1y12b5p.css';
import '../../css/z/zub_qmb8m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ol1y12b5p"/><path class="zub_qmb8m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:baseball-filled" {...props}></Icon>
