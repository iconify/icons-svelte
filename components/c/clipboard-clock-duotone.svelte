<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/l0-heisbr.css';
import '../../css/n/nygcshbpy.css';
import '../../css/i/iogsahb3j.css';
import '../../css/b/byw5_3baq.css';
import '../../css/e/emoy9fbht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="l0-heisbr"/><path class="nygcshbpy"/><path class="iogsahb3j"/><path class="byw5_3baq"/><path class="emoy9fbht"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:clipboard-clock-duotone" {...props}></Icon>
