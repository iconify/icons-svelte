<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/z/zw4w7tgmg.css';
import '../../css/i/i8-k0z0md.css';
import '../../css/s/s7lx10bdf.css';
import '../../css/w/wn-lt7b1h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="zw4w7tgmg"/><path class="i8-k0z0md"/><path class="s7lx10bdf"/><path class="wn-lt7b1h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:trowel-duotone" {...props}></Icon>
