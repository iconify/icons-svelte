<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/g/gt0phzxpq.css';
import '../../css/s/szcq0abbq.css';
import '../../css/o/o3h2ieber.css';
import '../../css/b/byiq_z4fn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="gt0phzxpq"/><path class="szcq0abbq"/><path class="o3h2ieber"/><path class="byiq_z4fn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:shopping-bag-remove-2" {...props}></Icon>
