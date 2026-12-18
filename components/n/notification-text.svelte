<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/j/j9oibyb_g.css';
import '../../css/y/y5hgedbao.css';
import '../../css/u/uaok_txdi.css';
import '../../css/y/y9yqvhb3r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="j9oibyb_g"/><path class="y5hgedbao"/><path class="uaok_txdi"/><path class="y9yqvhb3r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:notification-text" {...props}></Icon>
