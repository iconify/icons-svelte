<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/n/nxbol9nss.css';
import '../../css/k/kw5asmg6l.css';
import '../../css/p/p3poopb-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="nxbol9nss"/><path class="kw5asmg6l"/><path class="p3poopb-f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:calendar-day-first-duotone" {...props}></Icon>
