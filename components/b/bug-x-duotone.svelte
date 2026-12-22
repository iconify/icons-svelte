<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/d/d8kyamb5m.css';
import '../../css/x/xrygmlbkd.css';
import '../../css/s/scrjrq4pb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="d8kyamb5m"/><path class="xrygmlbkd"/><path class="scrjrq4pb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bug-x-duotone" {...props}></Icon>
