<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/j/j9oibyb_g.css';
import '../../css/p/p37xhb2ss.css';
import '../../css/y/yvpizobho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="j9oibyb_g"/><path class="p37xhb2ss"/><path class="yvpizobho"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:inbox-new" {...props}></Icon>
