<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/o/on5zrxi7y.css';
import '../../css/x/xrygmlbkd.css';
import '../../css/s/scrjrq4pb.css';
import '../../css/e/ezbp2m0pf.css';
import '../../css/h/h2g27lb-s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="on5zrxi7y"/><path class="xrygmlbkd"/><path class="scrjrq4pb"/><path class="ezbp2m0pf"/><path class="h2g27lb-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bug-stop-duotone" {...props}></Icon>
