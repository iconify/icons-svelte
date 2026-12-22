<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/lav1xjbya.css';
import '../../css/n/nygcshbpy.css';
import '../../css/i/iogsahb3j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lav1xjbya"/><path class="nygcshbpy"/><path class="iogsahb3j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:mail-clock-duotone" {...props}></Icon>
