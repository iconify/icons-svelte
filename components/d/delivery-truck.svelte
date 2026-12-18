<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fr_kmybpc.css';
import '../../css/b/bcn0mhx1l.css';
import '../../css/s/ssxvwii7s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fr_kmybpc"/><path class="bcn0mhx1l"/><path class="ssxvwii7s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:delivery-truck" {...props}></Icon>
