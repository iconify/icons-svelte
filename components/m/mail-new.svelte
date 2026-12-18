<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/l/lryy93byj.css';
import '../../css/p/p8_a1977c.css';
import '../../css/j/j9oibyb_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="lryy93byj"/><path class="p8_a1977c"/><path class="j9oibyb_g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mail-new" {...props}></Icon>
