<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/z/zq-gpf4rq.css';
import '../../css/j/jbnjhv1bi.css';
import '../../css/p/pz49pixuy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="zq-gpf4rq"/><path class="jbnjhv1bi"/><path class="pz49pixuy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mail-star-2" {...props}></Icon>
