<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/g/gt0phzxpq.css';
import '../../css/s/szcq0abbq.css';
import '../../css/l/lrdd_4f8h.css';
import '../../css/x/xvymcybwt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="gt0phzxpq"/><path class="szcq0abbq"/><path class="lrdd_4f8h"/><path class="xvymcybwt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:shopping-bag-add-2" {...props}></Icon>
