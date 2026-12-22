<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/g/gkc7p4b7j.css';
import '../../css/e/ej4f99tsi.css';
import '../../css/o/oix72ibkt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gkc7p4b7j"/><path class="ej4f99tsi"/><path class="oix72ibkt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:badge-question-mark-duotone" {...props}></Icon>
