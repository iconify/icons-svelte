<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/s/sqyq1r_ny.css';
import '../../css/q/q6jngzbaq.css';
import '../../css/u/u4xj3fbho.css';
import '../../css/f/f-e7xcgmp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="sqyq1r_ny"/><g class="q6jngzbaq"><path class="u4xj3fbho"/><path class="f-e7xcgmp"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-up-twotone" {...props}></Icon>
