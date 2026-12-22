<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/h/hsa5mvjcq.css';
import '../../css/l/li4h2ebqt.css';
import '../../css/s/scrjrq4pb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hsa5mvjcq"/><path class="li4h2ebqt"/><path class="scrjrq4pb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bug-duotone" {...props}></Icon>
