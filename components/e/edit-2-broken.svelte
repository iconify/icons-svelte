<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/e/ednuef8pg.css';
import '../../css/h/hwzpk5b1g.css';
import '../../css/u/ukkt10b5k.css';
import '../../css/m/mq12fvblu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="ednuef8pg"/><path class="hwzpk5b1g"/><path class="ukkt10b5k"/><path class="mq12fvblu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:edit-2-broken" {...props}></Icon>
