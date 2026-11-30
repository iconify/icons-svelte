<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/m/m2jz3fbvq.css';
import '../../css/r/rtiz7ib1k.css';
import '../../css/w/wvc8ibboi.css';
import '../../css/m/m_s6vbc5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="m2jz3fbvq"/><path class="rtiz7ib1k"/><path class="wvc8ibboi"/><path class="m_s6vbc5r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:pizza" {...props}></Icon>
