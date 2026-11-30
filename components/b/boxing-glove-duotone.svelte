<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/h/hdc19w1qe.css';
import '../../css/s/si48fvbvt.css';
import '../../css/p/p8-to-b6p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hdc19w1qe"/><path class="si48fvbvt"/><path class="p8-to-b6p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:boxing-glove-duotone" {...props}></Icon>
